在回答这个问题前，我们先想想读论文的目的是什么？

**其一，学习别人的思路**；其二，发出自己的论文。

在我的观点里，AI擅长帮你实现第一个目的，但不擅长实现第二个目的。具体我会在后面关于"context limitations"里讲。

AI is good at teaching. 但是，想要全面激发ai的教学能力，需要用户想明白一些事情。

在AI出现之前，人是怎么学习的？

我想按比较传统的老师-学生 pair的思路来讲这件事，原因有二：第一，我们这一代从小就是这样学习，这样讲比较容易让人接受，也容易适应这个方法；第二，老师-学生 和 AI-用户 有很好的相似性。

想象一下你高中时期是如何学习《简单的三角恒等变换》这一节的。老师在讲台上讲：“奇变偶不变，符号看象限。”你在脑子和笔记本上记下这句话。随后，老师举了一些例题，先自己讲一遍怎么做，然后给一些新的例题让同学们做。最后，布置作业，进行周测，一步步修正你对这句话的理解。

这一过程可以提炼为：**接触知识->初步理解->实例辅助->理解对齐**，最后在你大脑中以适当的形式**压缩保存**起来。

AI很擅长后面三个步骤，帮助你理解一个知识，举一些例子来辅助，提出一些非常刁钻的问题确认你确实理解了。*但接触知识和压缩知识，这部分得靠你自己。*

How does I use AI for paper reading?

对于一篇paper来说，其最重要的部分是introduction和motivation。这两个部分一定要弄到100%的明白（*你可以让AI对你疯狂提问，看看你到底和这篇论文瞄准的东西对齐了没有*）。这可以帮助你：

1. know what truly matters in this field
2. know what is a good idea(if the paper isn't a shit) and how to pose a good idea
3. 了解这个领域的定位(e.g. software prefetching is part of data movement, something else like data compression may also be one part of data movement)
4. know whether this paper is a shit(and to help you avoid shit ideas)
5. know how to tell a good story before show your design

introduction会简要地介绍这篇论文的设计，如果你觉得这个论文的idea很有意思，设计也有有趣，那么就可以继续精读下去了。如果你已经发现这是一篇shit paper，剩下的部分略过就行了（*也可以让ai帮你在这种论文里掏点小的idea*）。

好的论文的design部分可以精读，设计里的逻辑也很有趣，能让你学到很多，也可以借助ai进行对齐。

剩下部分一般就没什么意思了，你让ai帮你读读，筛选一些小点就可以了。（e.g. 论文有没有比较新颖的评估方法或者在评估过程中有什么有趣的发现）。

READ a paper do NOT equal FINISH a paper.

回到最开始那两个目的：1. 学习论文 2.发出自己的论文

对于第一点，我们要求做到，别人问你这个论文里的什么问题，你都得回答上来，包括但不限于：

1. 为什么作者要解决这个问题？（general）
2. 对于.......，作者是如何设计的？（a little bit detailed）
3. 作者为什么在这里放2个bit，而在另一个地方放1bit？（highly detailed）

除了这个问题：**读了这个论文能对你发论文有什么帮助？或者说，你有什么新的idea？And，你有什么想反驳这篇paper的吗？**

That's the second goal. 这个目标不能由AI来做（for context limitations)。You need to read a lot of paper, several days after you look at the same paper again, and you say "Oh!!! It can be improved through..." or "Emmm... if in that situation, does this method still work?" 这部分AI帮不了你了。

