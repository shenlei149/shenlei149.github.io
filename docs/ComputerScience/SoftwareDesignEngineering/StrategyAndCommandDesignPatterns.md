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

### 与访问者模式比较
尽管策略模式和访问者模式在实现上有相似之处，但这两个设计模式的特性相当不同。在访问者模式中，我们将一般性的添加操作确定为变化点，因此我们创建了一个抽象，使得每个人都能轻松地添加操作，副作用是添加新的形状不再容易了。策略模式中将单个函数的实现细节确定为变化点。在为这些实现细节引入抽象之后，仍旧能够轻松地添加新的形状，但是无法轻松地添加新的操作。添加一个操作仍旧需要侵入式地添加一个虚成员函数。因此策略模式和访问者模式的意图恰恰相反。

如果能够结合两者的优势，那将是一个不错的解决方案。很遗憾这条路行不通，无论先应用哪种设计模式，都会锁定其中一个自由度。因此我们应该记住它们的优缺点，根据实际更可能变化的维度来选择合适的设计模式。不过，静态多态中是可以结合两者的，但是需要在编译期确定所有的类型和策略，它自有它的弊端。

### 缺点
首先，每个操作的实现细节已经被提取出来了并且进行了隔离，不过这个操作本身还是具体类型的一部分。因此无法轻松地添加操作。

其次，尽早识别出变化点是很有必要且值得的事情，否则就需要大规模重新设计。当然，这并不意味着应该为了避免重新设计而事先采用策略实现一切。这很快就会导致过度设计。首次出现某个实现细节可能变化或者希望有多个实现的迹象时，应当尽快实施必要的修改。

第三，如果通过基类来实现策略，性能必然会因额外的间接层而受到影响。性能也会受到手动分配内存、由此产生的内存碎片以及众多指针带来的各种间接调用的影响。这是意料之中的事情，我们需要权衡的是灵活度和可能的性能损失。

最后，单个策略应当处理单个操作或一小组内聚的函数，否则就会违反 SRP。如果需要提取多个操作的实现细节，就必须有多个策略基类和多个数据成员，它们都可以通过注入的方式来设置。比如下面的例子就额外添加了 `Serialize()` 成员函数。这种实现会导致基类数量增加，并且包含多个指针，但是能够配置多个不同的策略。
```cpp
class Circle;

class DrawCircleStrategy
{
public:
	virtual ~DrawCircleStrategy() = default;

	virtual void Draw(const Circle &circle) const = 0;
};

class SerializableCircleStrategy
{
public:
	virtual ~SerializableCircleStrategy() = default;

	virtual void Serialize(const Circle &circle) const = 0;
};

class Circle : public Shape
{
public:
	Circle(double radius, DrawCircleStrategy *drawStrategy, SerializableCircleStrategy *serializeStrategy)
		: radius_(radius)
		, drawStrategy_(drawStrategy)
		, serializeStrategy_(serializeStrategy)
	{}

	void Draw() const override { drawStrategy_->Draw(*this); }

	void Serialize() const override { serializeStrategy_->Serialize(*this); }

private:
	double radius_;
	DrawCircleStrategy *drawStrategy_;
	SerializableCircleStrategy *serializeStrategy_;
};
```

### 静态策略模式
策略模式不仅限于动态多态，借助模板在静态多态中也能实现。通过将策略作为模板参数传入类模板，我们可以在编译期确定具体的策略类型，从而避免运行时的多态开销。这种方法通常被称为基于策略的设计（`policy-based design`）。下面是两个 C++ STL 中的例子，`std::partition()` 和 `std::sort()` 都利用了策略设计模式，`UnaryPredicate` 和 `Compare` 参数分别代表了策略，允许我们指定元素的划分规则和排序规则。
```cpp
namespace std
{

template<typename ForwardIt, typename UnaryPredicate>
constexpr ForwardIt partition(ForwardIt first, ForwardIt last, UnaryPredicate p);

template<typename RandomIt, typename Compare>
constexpr void sort(RandomIt first, RandomIt last, Compare comp);

} // namespace std
```
我们可以把这个思想用于形状绘制的例子中，通过将 `DrawCircleStrategy` 作为模板参数传入 `Circle` 类，从而在编译期确定具体的绘制策略类型。不过我们失去了运行时调整 `Circle` 实例的绘制策略的能力。此外，现在不再只有一个 `Circle` 类了，每种绘制策略都会对应一种 `Circle` 的实例化。另一个缺点是模板类通常位于头文件，这样就失去了将细节隐藏到源文件中的能力。总之，不存在完美的解决方案，所谓正确方案的选择依赖于实际的上下文。

## 优先使用组合
继承被宣传为一种非常自然、直观的建模方式，但是事实证明它比想象中要难用得多。

首先，继承被描述为简化代码的复用。但是实际看起来并不是这样。继承并不关乎复用基类中的代码，而是让基类被那些以多态方式使用它的代码所复用。换句话说，继承的真正价值在于多态，而不是代码复用。通过抽象来表达功能，创造了复用代码的机会，基类和派生类的代码量可能不小，也并没有真的复用，但是使用者可以通过多态复用基类的接口。也就是说，真正的可复用性是由某个类型的多态使用创造的，而不是多态类型本身创造的。

其次，继承号称有助于解耦，这固然是对的，不过凡事都有两面性，继承同样会带来耦合。实现访问者模式的时候，继承会强迫你接受某些实现细节。在经典的访问者模式中，必须按照 `Visitor` 基类的纯虚函数来实现，在函数参数和返回类型方面也没有余地，因为都被固化下来了。策略模式中，继承强制形成了一种结构性耦合，导致了层次更深的继承体系，从而增加了理解和维护的难度。

继承本身并没有问题，使用它也没有错。这是一个强大的特性，如果使用得当，能带来很多收益。可问题就出在使用得当上。继承很难被正确地使用，常常无意间被误用，甚至是被滥用。正如 Michael Feathers 所说：

> fell out of favor in the 1990s when many people in the OO community noticed that inheritance can be rather problematic if it is overused.

在很多场景下，继承既不是正确的方法也不是正确的工具。大部分时候，更可取的做法是组合。策略模式就是一种组合而不是继承。正是引入抽象并聚合相应的数据成员，才使得策略模式如此强大，而不是基于继承的不同策略实现。大部分的设计模式都建立在组合之上，而不是继承，它们都允许通过继承进行扩展，但是自身是通过组合得以实现的。

> Delegate to Services: Has-A Trumps Is-A.
>
> Andrew Hunt and David Thomas, The Pragmatic Programmer

## 命令模式
命令模式（`command pattern`）的意图是将一个请求封装成一个对象，从而使你可以用不同的请求对客户进行参数化，对请求排队或记录请求日志，以及支持可撤销的操作。

下图是 GoF 原始的 UML 描述。

![](./images/cpsd_0507.png)

这是一种基于 OO 的命令模式的实现，`Command` 基类引入了一层抽象。这使得任何人都可以实现一种新的 `ConcreteCommand`。该 `ConcreteCommand` 可以做任何事情，甚至可以对某种 `Receiver` 执行操作。命令的效果由某类特定的 `Invoker` 通过抽象基类来触发。

下面是命令模式的具体示例。`CalculatorCommand` 类是一个基类，有两个纯虚函数 `Execute()` 和 `Undo()`，分别表示执行命令和撤销命令的操作。`Add` 和 `Subtract` 表示计算器可能执行的命令，都派生自 `CalculatorCommand` 基类。
```cpp
//---- <CalculatorCommand.h> ----------------

class CalculatorCommand
{
public:
	virtual ~CalculatorCommand() = default;

	virtual int Execute(int i) const = 0;
	virtual int Undo(int i) const = 0;
};

//---- <Add.h> ----------------

#include <CalculatorCommand.h>

class Add : public CalculatorCommand
{
public:
	explicit Add(int operand)
		: operand_(operand)
	{}

	int Execute(int i) const override { return i + operand_; }

	int Undo(int i) const override { return i - operand_; }

private:
	int operand_ {};
};

//---- <Subtract.h> ----------------

#include <CalculatorCommand.h>

class Subtract : public CalculatorCommand
{
public:
	explicit Subtract(int operand)
		: operand_(operand)
	{}

	int Execute(int i) const override { return i - operand_; }

	int Undo(int i) const override { return i + operand_; }

private:
	int operand_ {};
};
```
得益于 `CalculatorCommand` 这个继承体系，`Calculator` 自身的实现可以相当简单。
```cpp
//---- <Calculator.h> ----------------

#include <CalculatorCommand.h>
#include <stack>

class Calculator
{
public:
	void Compute(std::unique_ptr<CalculatorCommand> command);
	void UndoLast();

	int Result() const;
	void Clear();

private:
	using CommandStack = std::stack<std::unique_ptr<CalculatorCommand>>;

	int current_ {};
	CommandStack stack_;
};

//---- <Calculator.cpp> ----------------

#include <Calculator.h>

void Calculator::Compute(std::unique_ptr<CalculatorCommand> command)
{
	current_ = command->Execute(current_);
	stack_.push(std::move(command));
}

void Calculator::UndoLast()
{
	if (stack_.empty())
	{
		return;
	}

	auto command = std::move(stack_.top());
	stack_.pop();

	current_ = command->Undo(current_);
}

int Calculator::Result() const { return current_; }

void Calculator::Clear()
{
	current_ = 0;
	CommandStack {}.swap(stack_); // Clearing the stack
}
```

这个设计遵循了 SOLID 原则。由于变化点已经通过命令模式提取出来了，因此遵循 SRP 原则。SRP 同时也为 OCP 提供了支持，使我们能够添加新的操作而无须修改任何现有代码。最后，如果 `Command` 基类的所有权被恰当地分配给高层，那么这个设计也遵循 DIP。

![](./images/cpsd_0508.png)
