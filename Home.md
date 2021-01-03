2020.12.23
---
# 计算器构思

## UI设计

UI顶部为输入和结果展示的文本框，文本框下添加按钮，按钮的内容为数字0-9、小数点、+、-、*、/、=、退格ce、清空c，大致如下图所示

![计算器UI](https://github.com/BartoY/Calculator-Design/blob/main/image-20201224141925433.png)

UI界面通过Swing组件来设计。

JPanel称之为“面板”，可以加在窗体上以实现我们想要的各种布局。

实现所需图形组件：

JFrame用来实现窗体，可以在此处定义窗口的大小。

JLabel 标签元素组件类 显示文字或者图片。

JTextField 文本输入框元素组件类 接收输入信息，将输入信息显示出来。

JButton 按钮元素组件类 显示文字或图片，提供一个点击效果。

## 实现的功能

本次设计目的为实现一个最基础的计算器，所实现的功能包括对输入的两个数据进行加减乘除的操作，并将得到的结果返回到文本框进行展示。

+、-、*、/操作对输入的符号前后两个数字进行相加、相减、相乘或相除。然后通过“=”将计算的结果输出到文本框中。

退格操作ce，将文本框内最后输入的一个字符清除，实现逻辑为存储当前文本框的内容，计算文本长度，然后对长度减一，再将改文本输出。

清空操作c，将输出的所有数字清空，实现逻辑为将空文本直接覆盖在当前文本框。



## 事件监听

动作事件监听器是Swing中比较常用的事件监听器，很多组件的动作都会使用它监听，像按钮被里击、列表框中选择一项等。与动作事件监听器有关的信息如下。

- 事件名称：ActionEvent。
- 事件监听接口: ActionListener。

事件监听需要监听当前按钮所输入的内容和操作，以及当前文本框中的内容。对监听到的事件跳转到相应的操作，比如，点击按钮时将相应的数字或符号输出到文本框内。

---
2020.12.26
---
# 计算器实现

## UI设计实现

### 窗体实现

JFrame 用来设计类似于 Windows 系统中窗口形式的界面。JFrame 是 Swing 组件的顶层容器，该类继承了 AWT 的 Frame 类，支持 Swing 体系结构的高级 GUI 属性。

JFrame 类的常用构造方法如下所示。

- JFrame()：构造一个初始时不可见的新窗体。

- JFrame(String title)：创建一个具有 title 指定标题的不可见新窗体。

  

将窗体命名为“计算机1.0”，并设置窗体的位置以及大小，最后窗体设置了可见、不可调整大小以及可关闭。详细代码如下：

```java
        JFrame frame = new JFrame("计算器1.0");
        frame.setBounds(100,100,385,620);
		
	frame.setVisible(true);
        frame.setResizable(false);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
```

### 布局设计实现

JPanel 是一种中间层容器，它能容纳组件并将组件组合在一起，但它本身必须添加到其他容器中使用。JPanel 类的构造方法如下。

- JPanel()：使用默认的布局管理器创建新面板，默认的布局管理器为 FlowLayout。

- JPanel(LayoutManagerLayout layout)：创建指定布局管理器的 JPanel 对象。

  

定义了两块面板，其中面板一添加了文本框并将其放置在面板顶部，布局管理器为 BoraderLayout，面板二用来放置已经定义好的按钮，布局管理器为 FlowLayout。具体代码如下：

```java
	JPanel panel1 = new JPanel();
        JPanel panel2 = new JPanel();

	panel1.add(textField);
        panel1.setLayout(new BorderLayout());
        panel2.setLayout(new FlowLayout());
	panel2.add(buttons[i]);

	frame.add(panel1,BorderLayout.NORTH);
        frame.add(panel2,BorderLayout.CENTER);
```

**按钮设计**

按钮是图形界面上常见的元素，在前面已经多次使用过它。在 Swing中按钮是 JButton 类的对象，JButton 类的常用构造方法如下。

- JButton()：创建一个无标签文本、无图标的按钮。

- JButton(Icon icon)：创建一个无标签文本、有图标的按钮。

- JButton(String text)：创建一个有标签文本、无图标的按钮。

- JButton(String text,Icon icon)：创建一个有标签文本、有图标的按钮。

按钮部分首先定义了大小为20的按钮数组，然后依次对每个按钮进行赋值，将所有按钮依次添加到panel2当中并定义按钮大小和字体格式，详细代码如下：

```java
	JButton[] buttons = new JButton[20];
	buttons[1] = new JButton("C");
        buttons[2] = new JButton("CE");

        buttons[3] = new JButton("/");
        buttons[4] = new JButton("7");
        buttons[5] = new JButton("8");
        buttons[6] = new JButton("9");

        buttons[7] = new JButton("*");
        buttons[8] = new JButton("4");
        buttons[9] = new JButton("5");
        buttons[10] = new JButton("6");

        buttons[11] = new JButton("-");
        buttons[12] = new JButton("1");
        buttons[13] = new JButton("2");
        buttons[14] = new JButton("3");

        buttons[15] = new JButton("+");
        buttons[16] = new JButton(".");
        buttons[17] = new JButton("0");
        buttons[18] = new JButton("=");

	for (int i = 1; i <= 18; i++) {
            if (i == 1 || i == 18) {
                buttons[i].setPreferredSize(new Dimension(175, 90));
                buttons[i].setFont(new Font("宋体", Font.CENTER_BASELINE, 25));
                panel2.add(buttons[i]);
            } else {

                buttons[i].setPreferredSize(new Dimension(85, 90));
                buttons[i].setFont(new Font("宋体", Font.CENTER_BASELINE, 25));
                panel2.add(buttons[i]);
            }
        }

```

**文本框设计**

Swing中使用 JTextField 类实现一个单行文本框，它允许用户输入**单行**的文本信息。该类的常用构造方法如下。

- JTextField()：创建一个默认的文本框。
- JTextField(String text)：创建一个指定初始化文本信息的文本框。
- JTextField(int columns)：创建一个指定列数的文本框。
- JTextField(String text,int columns)：创建一个既指定初始化文本信息，又指定列数的文本框。

本次设计文本框通过 JTextField来设计实现，先定义了一个新的文本框，然后设置了文本框的大小并对文本框中的字体进行设置，最后将文本框放置在panel1中，详细代码如下：

```java
	JTextField textField = new JTextField();
        textField.setPreferredSize(new Dimension(355,100));
	textField.setFont(new Font("宋体",Font.CENTER_BASELINE,25));
```

**UI实现界面如下图所示：**

![](https://github.com/BartoY/Calculator-Design/blob/main/image-20201225214822987.png)

**动作事件监听器**

动作事件监听器是Swing中比较常用的事件监听器，很多组件的动作都会使用它监听，像按钮被里击、列表框中选择一项等。与动作事件监听器有关的信息如下。

- 事件名称：ActionEvent。
- 事件监听接口: ActionListener。
- 事件相关方法：addActionListener() 添加监听，removeActionListener() 删除监听。
- 涉及事件源：JButton、JList、JTextField 等。

为每个按钮添加动作事件监听器,点击按钮后执行相应操作，例如，点击数字或符号按钮后在文本框内输入相应的数字或符号，点击清零或退格键后对文本框中的内容清空或退格，点击”=“按钮后对文本框中的内容进行判断执行两数的运算并得出结果返回到文本框内。详细代码如下：

```java
		//Monitor, which processes the event source and displays it to a text box

        // Button 'C', after listening to the button, clear
        buttons[1].addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                textField.setText("");
                s.delete(0, s.length());
            }
        });

        // Button 'CE', listen to button backspace
        buttons[2].addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                if (s.length() != 0) {
                    s.delete(s.length() - 1, s.length());
                    String str = s.toString();
                    textField.setText(str);
                }
            }
        });

        buttons[3].addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {

                if (s.length() != 0) {// The first number cannot be a division sign

                    int length = s.length();
                    String over = s.substring(length - 1, length);

                    if (!("/".equals(over))) {// Cannot continue to enter two divisions
                        s.append("/");
                        String str = s.toString();
                        textField.setText(str);
                    }
                }
            }
        });

        buttons[4].addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                s.append("7");
                String str = s.toString();
                textField.setText(str);
            }
        });

		// Click the button "=" to calculate the result
        buttons[18].addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                if (s.length() != 0) {
                    String ss = null;

                    // The first number cannot be an equal sign
                    if (s.toString().length() != 0) {

                        // The judgment is entered in THE GUI page. If it is a symbol plus a number, fill it with zero and assign the value to SS
                        if (s.toString().length() == 2) {
                            ss = s.insert(0, 0).toString();
                        } else {
                            ss = s.toString();
                        }

                    } else {// Input by keyboard. If it is a symbol plus a number, fill it with zero and assign the input value to SS
                        if (textField.getText().toString().length() == 2) {
                            StringBuffer stbu = new StringBuffer(textField.getText());
                            ss = stbu.insert(0, 0).toString();
                        } else {
                            ss = textField.getText().toString();
                        }

                    }

                    String index = "[-]|[+]|[/]|[*]";
                    String number[] = ss.split(index);//The split() method splits the string based on a given regular expression
                    int count = number.length;//The count record is split into segments

                    if (count > 2) {
                        textField.setText("暂未实现连续计算");

                    } else {
                        Double num[] = new Double[count];

                        for (int i = 0; i < count; i++) {
                            num[i] = Double.parseDouble(number[i]);

                        }

                        double result = 0;

                        if (ss.contains("*")) {
                            result = num[0];

                            for (int i = 1; i < count; i++) {
                                result *= num[i];
                            }
                        }
                        if (ss.contains("/")) {
                            result = num[0];

                            for (int i = 1; i < count; i++) {
                                if (num[i] == 0) {
                                    textField.setText("错误");
                                    return;
                                } else {
                                    result /= num[i];
                                }


                            }
                        }

                        if (ss.contains("-")) {
                            result = num[0];

                            for (int i = 1; i < count; i++) {
                                result -= num[i];
                            }
                        }

                        if (ss.contains("+")) {
                            result = num[0];

                            for (int i = 1; i < count; i++) {
                                result += num[i];
                            }
                        }

                        textField.setText(ss + "=" + result);
                    }

                }


            }
        });
```


