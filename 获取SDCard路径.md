	public static String getSDCardPath(Context con) {
		String path;
		if (Environment.MEDIA_MOUNTED.equals(Environment.getExternalStorageState())) {
			path = Environment.getExternalStorageDirectory().getPath();
		} else {
			path = con.getFilesDir().toString();
		}
		return path;
	}