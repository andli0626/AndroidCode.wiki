     try {
							String keyCommand = "input keyevent "+ KeyEvent.KEYCODE_MENU;
							Runtime runtime = Runtime.getRuntime();
							Process proc = runtime.exec(keyCommand);
						} catch (IOException e) {
							e.printStackTrace();
						}