#### 自定义样式
    
    < CheckBox
                                android:id= "@+id/sq_zsscxy_cb"
                                android:layout_width= "wrap_content"
                                android:layout_height= "wrap_content"
                                android:layout_gravity= "center_vertical"
                                android:background= "@null"
                                android:button= "@null"
                                android:drawableLeft="@drawable/check_bg"
                                android:text="自身生产的需要"
                                android:textColor= "@android:color/black"
                                android:textSize= "16.0sp" />
#### 自定义Selector

    <?xml version="1.0" encoding="utf-8"?>
    <selector xmlns:android="http://schemas.android.com/apk/res/android"]] > 

    <item android:drawable="@drawable/btn_check_off" android:state_checked="false" android:state_enabled="true" android:state_pressed="false"/>
    <item android:drawable="@drawable/btn_check_off" android:state_checked="false" android:state_enabled="true" android:state_pressed="true"/>
    <item android:drawable="@drawable/btn_check_on" android:state_checked="true" android:state_enabled="true" android:state_pressed="false"/>
    <item android:drawable="@drawable/btn_check_on" android:state_checked="true" android:state_enabled="true" android:state_pressed="true"/>
    <item android:drawable="@drawable/btn_check_off"/>

</selector>

