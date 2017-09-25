This is the layout that you need to add to display the view pager indicators.

    <LinearLayout
         android:id="@+id/_indicators"
         android:layout_width="0dp"
         android:layout_height="15dp"
         android:layout_marginBottom="32dp"
         android:gravity="center|center_vertical"
         android:orientation="horizontal"
         app:layout_constraintBottom_toBottomOf="parent"
         app:layout_constraintHorizontal_bias="0.0"
         app:layout_constraintLeft_toLeftOf="parent"
         app:layout_constraintRight_toRightOf="parent"/>

Here are some examples for the indicators in the drawable folder.

* Unselected

![](https://www.dropbox.com/s/lgfdhllwrwmx0ft/Unselected.png?dl=0)
* Selected

![](https://www.dropbox.com/s/3chlttfkzfzwxq3/Selected.png?dl=0)
