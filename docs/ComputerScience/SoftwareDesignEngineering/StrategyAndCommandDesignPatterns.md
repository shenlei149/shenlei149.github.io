本章讨论两个最常用的设计模式：策略模式（`strategy pattern`）和命令模式（`command pattern`）。

## 策略模式
假定我们实现一个 2D 图形工具，需要支持不同的几何图形，比如圆、正方形等，那么一个显而易见的设计如下。

![](./images/cpsd_0501.png)

假定我们使用 OpenGL 为 `Circle` 和 `Square` 类实现了 `Draw()` 函数。这么做有几个弊端。

首先，改变绘制形状的方式会非常困难，因为 `Circle` 和 `Square` 类依赖于 `Draw()` 的实现细节（即 OpenGL）。尽管它们只是基本的几何图形，使用它们的地方也不得不引入 OpenGL。如果想要支持多种图形库，这必然是一个问题。单纯剥离这个依赖可以通过增加一个中间抽象层来解决。这样，如果想使用 Metal 或者 Vulkan 库，只需要基于该抽象层添加 `MetalCircle` 或 `VulkanCircle` 等派生类即可。

![](./images/cpsd_0502.png)

假定我们给 `Shape` 类新增了一个 `serialize()` 函数，提供对象序列化的能力，每个具体的图形类可以使用不同的类库，比如 protobuf 或 Boost.Serialization。沿着上述思路，会导致相当复杂的继承层次和类的数量激增，维护成本非常高。像左边那样大家都继承现有基类？复用实现细节怎么办？比如 `OpenGLProtobufCircle` 和 `OpenGLBoostSerialCircle` 如何复用 OpenGL 的代码？像右边一样增加一个抽象层？结果是出现一个又深又复杂的层次。

![](./images/cpsd_0503.png)

出现上述问题的一个原因可能是太迷恋继承，正如 David Thomas 与 Andrew Hunt 在《The Pragmatic Programmer》中所言：

> Inheritance is rarely the answer.

这个问题中，改变不同形状的绘制方式是一个变化点，那么正确的方向是抽取、分离这个关注点。这就是策略模式的设计意图：定义一系列算法，把每个算法封装起来，并使它们可以相互替换。策略让算法可以独立于使用它的客户端而变化。

不再在派生类中实现虚函数 `Draw()`，而是为这件事引入另一个类。在经典的面向对象设计中，策略模式可以通过引入 `DrawStrategy` 类来实现。将 `Draw()` 隔离出去后，不必修改图形类本身就可以改变绘制方式，这满足了单一职责原则（SRP）。现在也能在无需修改已有代码的情况下引入 `Draw()` 的新实现，这满足了开闭原则（OCP）。

![](./images/cpsd_0504.png)

下面是一个朴素的实现，但还存在一些问题，稍后给出更好的版本。现在 `DrawStrategy` 带有一个虚析构函数和两个纯虚函数 `Draw()` 来分别处理 `Circle` 和 `Square` 的绘制逻辑。`Shape` 类无需改动，有一个纯虚的 `Draw()`。`Circle` 和 `Square` 有一个指向 `DrawStrategy` 的指针，通过它来调用具体的绘制策略。这样我们从外部指定了行为，通常称为依赖注入（`dependency injection`）；此外，我们还可以添加一个 `setter` 函数来动态更改绘制策略。
```cpp
class DrawStrategy
{
public:
	virtual ~DrawStrategy() = default;
	virtual void Draw(const Circle &circle) = 0;
	virtual void Draw(const Square &square) = 0;
};

class Shape
{
public:
	virtual ~Shape() = default;
	virtual void Draw() = 0;
};

class Circle : public Shape
{
public:
	Circle(DrawStrategy *strategy)
		: strategy_(strategy)
	{}

	void Draw() override { strategy_->Draw(*this); }

private:
	DrawStrategy *strategy_;
};

class Square : public Shape
{
public:
	Square(DrawStrategy *strategy)
		: strategy_(strategy)
	{}

	void Draw() override { strategy_->Draw(*this); }

private:
	DrawStrategy *strategy_;
};
```
假定我们现在想增加一个新的几何图形，比如三角形 `Triangle`，我们需要在 `DrawStrategy` 中添加一个新的纯虚函数 `Draw(const Triangle &triangle)`，并在每个具体的策略类中实现它。除此之外，这个修改会导致 `Circle` 和 `Square` 类也需要重新编译和测试，增加了维护成本。这正是朴素实现的缺点所在。

出现这个问题的原因在于 `DrawStrategy` 类对所有具体的图形类都有依赖。每当我们增加一个新的图形类，就会影响其他所有已经存在的图形类。这违背了接口隔离原则（ISP）：我们只定义了一个单一的基类 `DrawStrategy`，结果却把圆、正方形和三角形人为地耦合在了一起。这种耦合使得添加新的类型很困难。

要正确地实现策略设计模式，必须为每一种具体的图形类引入一个单独的策略基类。例如，对于 `Circle` 类，引入 `DrawCircleStrategy`；对于 `Square` 类，引入 `DrawSquareStrategy`；对于 `Triangle` 类，引入 `DrawTriangleStrategy`。这样，每个策略类只依赖于对应的图形类，新增图形类不会影响已有的图形类，从而避免了接口污染和不必要的耦合。

新的架构图如下所示。这里 `Circle` 和 `DrawCircleStrategy` 处于相同的架构层级，它们之间有相互依赖，但这种依赖是必要的，表明 `Circle` 拥有一个 `DrawCircleStrategy`，从而实现了依赖倒置，并且由于处于同一个层级，没有问题。

![](./images/cpsd_0505.png)

如果我们采用模板来实现不同的 `DrawStrategy`，就可以将 `DrawStrategy` 提升到更高的架构层级，复用代码并遵循 DRY 原则。如果一开始就使用这种方法，就不会落入人为耦合不同形状类的陷阱之中。基类的数量也并不会减少，只是被生成出来罢了。

![](./images/cpsd_0506.png)
