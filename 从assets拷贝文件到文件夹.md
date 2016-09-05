    public static void copyFileFromAss2Dir(Context con, String assfilename,String destpathname) throws IOException {
		InputStream fis = con.getResources().getAssets().open(assfilename);
		FileOutputStream fos = new FileOutputStream(destpathname);
		byte data[] = new byte[1024];
		int count;
		while ((count = fis.read(data)) != -1) {
			fos.write(data, 0, count);
		}
		fos.flush();
		fos.close();
		fis.close();
	}