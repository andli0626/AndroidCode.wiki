	// 使用JSONObject解析(没有转化为实体对象)
	private void parseJSONWithJSONObject(String jsonData) {
		String jsonstr = "[{\"id\":\"5\",\"version\":\"5.5\",\"name\":\"Angry Birds1111\"},{\"id\":\"6\",\"version\":\"7.8\",\"name\":\"WeChat1111\"},{\"id\":\"7\",\"version\":\"2.3\",\"name\":\"QQ1111\"}]";
		jsonData 	   = jsonstr;
		try {
			JSONArray jsonArray = new JSONArray(jsonData);
			for (int i = 0; i < jsonArray.length(); i++) {
				JSONObject jsonObject = jsonArray.getJSONObject(i);
				
				String id 		= jsonObject.getString("id");
				String name 	= jsonObject.getString("name");
				String version 	= jsonObject.getString("version");
				
				Log.d("andli", "id is " 		+ id);
				Log.d("andli", "name is " 		+ name);
				Log.d("andli", "version is " 	+ version);
			}
		} catch (Exception e) {
			e.printStackTrace();
		}
	}