# **GridView中各个item如何居中显示**
**两种方式：**
1. 在item的布局中组件中设置android:layout_gravity=”center_horizontal”。

可以在子item布局外面包一个父控件，里面想怎么搞怎么搞。代码如下：
`<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"`
    `android:layout_width="match_parent"`
    `android:layout_height="match_parent">`
    `<RelativeLayout`
        `android:layout_width="64dp"`
        `android:layout_height="64dp"`
        `android:layout_gravity="center_horizontal"`
        `android:layout_marginTop="4dp">`
    `</RelativeLayout>`
`</FrameLayout>`

这种方式好用。

2. 在adapter中把convertView设置成居中。代码如下：

`RelativeLayout.LayoutParams layoutParams = new RelativeLayout.LayoutParams(x, y);`
`layoutParams.addRule(RelativeLayout.CENTER_HORIZONTAL);`
`convertView.setLayoutParams(layoutParams);`

有很大个坑，首个item点击有问题，不能即时响应。

