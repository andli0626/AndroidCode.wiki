      // 测试 读取Assets下json文件
                        String jsonstr = getFromAssets("GetTaskList.json");
                        Object jsonObject = null;
                        try {
                            jsonObject = new JsonParser().parse(jsonstr).getAsJsonObject();
                        }catch (Exception e){
                            e.printStackTrace();
                        }

                        dataArray.clear();
                        dataArray.addAll(MSBBanShiAction.getSearchList(jsonObject));