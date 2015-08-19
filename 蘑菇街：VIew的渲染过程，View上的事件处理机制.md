很可惜没回答上来：



Drawing the layout is a two pass process: a measure pass and a layout pass. The measuring pass is implemented in measure(int, int) and is a top-down traversal of the View tree. Each View pushes dimension specifications down the tree during the recursion. At the end of the measure pass, every View has stored its measurements. The second pass happens in layout(int, int, int, int) and is also top-down. During this pass each parent is responsible for positioning all of its children using the sizes computed in the measure pass.

两条通道：
measure和Layout,measure自顶向下确定View的大小，最终所有View都有自己的大小，Layout流程：父View负责根据子View的大小确定其位置。

首先贴上官方解释：
When a View object's measure() method returns, its getMeasuredWidth() and getMeasuredHeight() values must be set, along with those for all of that View object's descendants. A View object's measured width and measured height values must respect the constraints imposed by the View object's parents. This guarantees that at the end of the measure pass, all parents accept all of their children's measurements. A parent View may call measure() more than once on its children. For example, the parent may measure each child once with unspecified dimensions to find out how big they want to be, then call measure() on them again with actual numbers if the sum of all the children's unconstrained sizes is too big or too small (that is, if the children don't agree among themselves as to how much space they each get, the parent will intervene and set the rules on the second pass).

总结下：View Tree自顶向下调用Measure()方法，返回时，View的getMeasuredWidth() and getMeasuredHeight()必须被设置，如果是ViewGroup,它的子View也必须设值。子View的measured width和measured height必须遵从父View的约束。如果子视图未确定大小，如wrap content，父View会测量每个子View得到每个子View想要的大小，如果子View总大小超过了父View的约束，那么，父View会干预指定子View的大小。


* MeasureSpec:三种模式，Unspecified,Exactly,At_most分别为不指定大小，确定大小（match-parent也是确定大小），最多，当子View是（wrap content的时候）
http://www.tuicool.com/articles/qmEVNju

* LayoutParams:大小
The measure pass uses two classes to communicate dimensions. The ViewGroup.LayoutParams class is used by View objects to tell their parents how they want to be measured and positioned. The base ViewGroup.LayoutParams class just describes how big the View wants to be for both width and height. For each dimension, it can specify one of:

an exact number
MATCH_PARENT, which means the View wants to be as big as its parent (minus padding)
WRAP_CONTENT, which means that the View wants to be just big enough to enclose its content (plus padding).
There are subclasses of ViewGroup.LayoutParams for different subclasses of ViewGroup. For example, RelativeLayout has its own subclass of ViewGroup.LayoutParams, which includes the ability to center child View objects horizontally and vertically.

总结一句话：制定View的大小

原理大概了解了。
