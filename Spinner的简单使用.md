      
	 private void initSpinner() {
            ArrayAdapter<String> adapter_dal = getSPAdapter();
            CodeItemDB codeItemDB = new CodeItemDB( this);
            List<CodeItem> listitem = codeItemDB.queryCodeItems( this,"ccf510c3-3f62-4d78-8a5a-26b444a7fbe5");
            adapter_dal.add( "请选择...");
             for (CodeItem ccm : listitem) {
                   if (ccm. itemText != null && ccm. itemText != "") {
                        adapter_dal.add(ccm. itemText);
                  }
            }
             jgSpinner.setAdapter(adapter_dal);
      }

      private ArrayAdapter<String> getSPAdapter() {
            ArrayAdapter<String> adapter = new ArrayAdapter<String>(this ,android.R.layout. simple_spinner_item);
            adapter.setDropDownViewResource(android.R.layout. simple_spinner_dropdown_item);
             return adapter;
      }
