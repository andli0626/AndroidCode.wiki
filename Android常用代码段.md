# android常用代码段
#### 按键事件
    @Override
      public boolean onKeyDown( int keyCode, KeyEvent event) {
             switch ( keyCode) {
             case KeyEvent. KEYCODE_BACK:
                  KEYCODE_BACK();
                   break;
             case KeyEvent. KEYCODE_MENU:
                  KEYCODE_MENU();
                   break;
            }
             return false;
      }
#### 动态生成UI
    Button button = new Button(this);
       addContentView(button, new LinearLayout.LayoutParams(LayoutParams. FILL_PARENT, LayoutParams.WRAP_CONTENT));
       
#### 中文乱码解决方法

    String str = "测试字符转换 hello word ";
    String strGBK = URLEncoder.encode(str, "UTF-8");
    System.out.println(strGBK);

    String strUTF8 = URLDecoder.decode(str, "UTF-8");
    System.out.println(strUTF8);
    
#### 常用的xml配置

    android:cacheColorHint = "#00000000" 解决listview拖动变黑
    Socket socket = new Socket("10.0.2.2", 8888);// 创建Socket对象

    Toast.makeText(this, "", 2000).show();
    android:background="#770000ff" 
    android:layout_height="@dimen/topmenu_height"
    android:background="#FFFF00" 黄色
    android:textColor="#FFFFFF"  白色
    android:textColor="#FFFF00"

    android:textAppearance="?android:textAppearanceMedium"

      android:layout_width="40px"
    android:layout_height="wrap_content"
    android:text="跑马灯测试1 2 3 4 5 6 7 8 9 0 "
    android:textSize="20sp"

    android:textColor
    android:autoLink

    android:singleLine="true"
    android:layout_alignParentTop="true"

    android:maxLength="3"  限制字符数量
    android:inputType="number"  限制输入的类型
    android:hint="为空时显示"

    android:drawableLeft="@drawable/title"  在文本框里添加图片
    android:background=""

#### 跑马灯的设置：单行显示，设置显示的宽度，获取焦点 

    android:ellipsize="marquee"
    android:singleLine="true"
    android:focusable="true"
    android:marqueeRepeatLimit="marquee_forever"
    android:focusableInTouchMode="true"
    android:scrollHorizontally="true"

#### 隐藏输入法 

getWindow().setSoftInputMode(WindowManager.LayoutParams.SOFT_INPUT_STATE_ALWAYS_HIDDEN);