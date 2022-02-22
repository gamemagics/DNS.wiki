## 在场景里引用DNS
### 引入DNS
DNS对话框是一个插件，这意味着你需要将他放在addons文件夹下。但是DNS并没有扩展Editor Plugin，所以普通的导入无法起作用，请手动将文件夹复制到addons下面。

### 加载单例
DNS是一个单例，所以请像设置其他单例对象一样设置他：

![image.png](https://s2.loli.net/2022/02/22/1rnpFLzYI5g4Qo8.png)

然后就可以在你的脚本中调用了。DNS的启动函数名字叫做`StartDialogue`，只有一个参数，包含你需要使用的对话脚本。如果你使用C#，请像这样调用它：
```c#
var dialogueBox = GetNode<CanvasLayer>("/root/DialogueBox");
dialogueBox.Call("StartDialogue", "res://Dialogues/test.dd");
```

### 配置对话框样式
对话框场景可以随着你的需要进行修改，只要不改变类型兼容性，则不会有任何问题。
如果你需要修改对象名称，请同时修改这些`NodePath`：

![image.png](https://s2.loli.net/2022/02/22/1kMAnFBHdXi5N4E.png)

### 处理输入
你需要自己注册三个键位：
+ `Next Key`：玩家播放下一段对话、跳过对话动画、选择选项的按键，默认值`dialogue_next`
+ `Up key`：玩家向上移动选项的按键，默认值`dialogue_up`
+ `Down Key`：玩家向下移动选项的按键，默认值`dialogue_down`

你无需在代码中处理任何输入相关的内容。如果这些键位不符合你的需求，你可以在设置`NodePath`的地方找到它们。

## 如何编写脚本
### 显示一句话
DNS使用换行进行分割，所有显示的对话必须包含在引号中。你可以像这样编写对话：
```
"Hello!"
"I'm new here."
```
### 多语言支持
DNS使用Godot默认的多语言支持，你需要在Project Settings里导入多语言文件，然后在DNS文件中这样给出标签：
```
@"hello"
```

如果你在多语言中设定了`hello`对应的中文是“你好”，你可以在运行时看到你好而不是hello（请确保你设置了字体）。

### 设置角色头像、名称和音效
你可以在场景父节点直接添加角色头像和音效数据：

![image.png](https://s2.loli.net/2022/02/22/7NrnsqSyz93gCLc.png)

这样你就可以在后续的内容中使用它们。你也可以调用`void AddCharacter(Ref<Texture> avatar, Ref<AudioStream> sound, String name)`函数添加它们。

在脚本中，你可以这样切换当前使用的角色信息：
```
[Player]
[NPC]
```

### 选项和标签
如果你需要设置选项，请使用流操作符和`goto`语句：
```
>> "I'm new here." goto new
>> "I've done." goto done

```

引号的内容会被显示给玩家，而goto决定了玩家选择该选项后跳转到哪里。DNS目前支持最多4个选项。

为了设置一个跳转标签，你可以这样做：
```
new:
```
只需要一个冒号，非常简单！这样`goto new`就会跳转到当前位置运行。

### 退出对话
你必须显式地声明结束对话这件事。只需要一句话即可：
```
quit
```
否则，对话将继续播放下去，甚至引起错误！你可以在任何地方调用这句话。

### 运行时
有些内容需要运行时才能决定，比如对话的内容可能取决于玩家手上的苹果数量。

运行时脚本仍然使用C#/GD Script编写。请编写后将它们挂载在场景中，并且在脚本开头设置：
```
# Runtime node path
```
`#`后的内容为你的`NodePath`，我们会从该对象那里获取运行时数据。

你可以像这样调用一个函数：
```
goto CheckApples()
PrintTest()
```

如果你的函数要用于`goto`，请确保它返回一个String。

如果你需要将内容嵌入到普通的字符串中，请这样使用：
```
"You only have {{GetApplesCount}}."
```
两个大括号间的函数名无需再添加小括号（也暂时不要添加空格，解释器无法解析）。

## 一个完整的例子
DD文件：
```
# DialogueJob

[Player]
"Hello!"
[NPC]
"Hello."
>> "I'm new here." goto new
>> "I've done." goto done

new:
[Player]
"I'm new here."
"What should I do?"
[NPC]
@"five_apples"
quit

done:
[Player]
"I've done."
[NPC]
"Let me see."
"..." as 3
goto CheckApples()

enough:
"Well done boy!"
quit

less:
"You only have {{GetApplesCount}}."
"Just do it!"
PrintTest()
quit
```

C#：
```
using Godot;
using System;

public class TestDialogueJob : Node {

    public override void _Ready() {
    }

    public String CheckApples() {
        return "less"; // for test
    }

    public String GetApplesCount() {
        return "3 apples"; // for test
    }

    public void PrintTest() {
        GD.Print("rua"); // for test
    }
}

```
