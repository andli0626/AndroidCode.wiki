
#### 获取Android SDK版本

    public static int getSDKVersion() {
		int osVersion;
		try {
			osVersion = Integer.valueOf(android.os.Build.VERSION.SDK);
		} catch (NumberFormatException e) {
			osVersion = 0;
		}
		Log.i("andli","SDK版本："+osVersion);
		return osVersion;
	}

#### SDK版本


    API等级1：    Android 1.0
    API等级2：    Android 1.1 Petit Four
    API等级3：    Android 1.5 Cupc    Ake
    API等级4：    Android 1.6 Donut
    API等级5：    Android 2.0 Écl    Air
    API等级6：    Android 2.0.1 Écl    Air
    API等级7：    Android 2.1 Écl    Air
    API等级8：    Android 2.2 - 2.2.3 Froyo
    API等级9：    Android 2.3 - 2.3.2 Gingerbre    Ad
    API等级10：   Android 2.3.3-2.3.7 Gingerbre    Ad
    API等级11：   Android 3.0 Honeycomb
    API等级12：    Android 3.1 Honeycomb
    API等级13：    Android 3.2 Honeycomb
    API等级14：    Android 4.0 - 4.0.2 Ice Cre    Am S    Andwich
    API等级15：    Android 4.0.3 - 4.0.4 Ice Cre    Am S    Andwich
    API等级16：    Android 4.1 Jelly Be    An
    API等级17：    Android 4.2 Jelly Be    An
    API等级18：    Android 4.3 Jelly Be    An
    API等级19：    Android 4.4 KitK    At
    API等级20：    Android 4.4W
    API等级21：    Android 5.0 Lollipop
    API等级22：    Android 5.1 Lollipop
    API等级23：    Android 6.0 M    Arshm    Allow
