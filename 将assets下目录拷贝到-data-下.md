	public static void deepFile(Context con, String path) {
		String sdpath = getSDCardPath(con)+"/";
		try {
			String str[] = con.getAssets().list(path);
			if (str.length > 0) {
				// 如果是目录
				File file = new File(sdpath + path);
				if (!file.exists()) {
					file.mkdirs();
				}
				for (String string : str) {
					path = path + "/" + string;
					deepFile(con, path);
					path = path.substring(0, path.lastIndexOf('/'));
				}
			} else {
				// 如果是文件
				InputStream is = con.getAssets().open(path);
				FileOutputStream fos = new FileOutputStream(new File(sdpath+ path));
				byte[] buffer = new byte[1024];
				while (true) {
					int len = is.read(buffer);
					if (len == -1) {
						break;
					}
					fos.write(buffer, 0, len);
				}
				is.close();
				fos.close();
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
	}