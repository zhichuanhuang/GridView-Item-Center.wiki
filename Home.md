# **GridView中各个item如何居中显示**
**两种方式：**
1. 在item的布局中组件中设置android:layout_gravity=”center_horizontal”。
这种方式存在缺陷，因为item布局里面可能很多子控件，不要处理。
2. 在adapter中把convertView设置成居中。代码如下：
***

RelativeLayout.LayoutParams layoutParams = new RelativeLayout.LayoutParams(x, y);
layoutParams.addRule(RelativeLayout.CENTER_HORIZONTAL);
convertView.setLayoutParams(layoutParams);

