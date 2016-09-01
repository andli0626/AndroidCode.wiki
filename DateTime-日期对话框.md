#### 日期对话框

       private Calendar mCalendar ;
  
       mCalendar = Calendar.getInstance ();
       private SimpleDateFormat df = new SimpleDateFormat("yyyy-MM-dd" );// 格式化日期
       date_et.setOnClickListener( new EditText.OnClickListener() {
                   public void onClick(View v) {
                         // 构建一个日期对话框
                         new DatePickerDialog(QWT_CopyLicenseplateView.this ,
                                     selectDateListener, //
                                     mCalendar.get(Calendar.YEAR ),//
                                     mCalendar.get(Calendar.MONTH ),//
                                     mCalendar.get(Calendar.DAY_OF_MONTH )).show();
                  }
            });
            
            
       /**日期选择对话框的DateSet事件监听*/
       private DatePickerDialog.OnDateSetListener selectDateListener = new DatePickerDialog.OnDateSetListener() {
             @Override
             public void onDateSet(DatePicker view, int year, int monthOfYear,
                         int dayOfMonth) {
                   mCalendar.set(Calendar. YEAR, year);
                   mCalendar.set(Calendar. MONTH, monthOfYear);
                   mCalendar.set(Calendar. DAY_OF_MONTH, dayOfMonth);
                   date_et.setText( df.format( mCalendar.getTime()));
            }
      };
