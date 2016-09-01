#### 一.输入指定内容
必须以字母开头，4-16个字符(包括字母、数字、下划线) 
  android:digits="0123456789abcdefghigklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ_"
  
#### 二.失去焦点事件
  
  
       //监听焦点事件
    etLoginId.setOnFocusChangeListener(new OnFocusChangeListener() {

    @Override
    public void onFocusChange(View v, boolean hasFocus) {
        if(!hasFocus){
        Log.i("andli", "失去焦点");
        setHeadImg();
        }

    }
    });


#### 三.点击键盘搜索按键
 
  
      keyTxt.setOnEditorActionListener(new EditText.OnEditorActionListener() {

    @Override
    public boolean onEditorAction(TextView v, int actionId, KeyEvent event) {
    if (actionId == EditorInfo.IME_ACTION_SEARCH)    
                 {    
    dosearch();
                 }  
    return false;
    }
    });

