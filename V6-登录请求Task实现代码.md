    
#### 一. 请求登录

    private Object checkLogin() {
        JsonObject paras = new JsonObject();

        // 已登录
        if (MOACommonAction.isLogin()) {
            paras.addProperty("LoginID",  MOABaseInfo.getUserLoginId());
            paras.addProperty("Password", MOABaseInfo.getUserPassword());
        }
        // 未登录
        else {
            paras.addProperty("LoginID",  loginId);
            paras.addProperty("Password", MDUtil.authPassword(psw));
        }
        paras.addProperty("SoftVersion", "6.0.0");
        paras.addProperty("DeviceNum",   PhoneUtil.getDeviceId(AppUtil.getApplicationContext()));

        // 请求登录接口 UserLogin_V6
        JsonObject bs = MOACommonAction.request(paras, "UserLogin_V6");

        return bs;
    }
#### 二. MOACommonAction（通用Action）发起request
    public static JsonObject request(JsonElement paras, String method) {
        String url = "";

        if (FrmInterfaceList.frameIntefaceArray.contains(method)) {
            // 框架方法
            url = MOACommonAction.getMobileFrameRequestUrl(method);
        } else {
            // OA接口方法
            url = MOACommonAction.getMobileOARequestUrl(method);
        }

        return request(paras, method, url);
    }
#### 三. request

    /* 请求接口 */
    public static JsonObject request(JsonElement paras, String method, String url) {

        if (TextUtils.isEmpty(url)) {
            return request(paras, method);
        }

        try {

            if (!url.endsWith(method)) {
                url += "/" + method;
            }

            String requestBody = MOACommonAction.getRequestJson(paras).toString();

            Log.i("andli", "requestURL"+url);
            Log.i("andli", "requestBody"+requestBody);

            MOABaseAction.writeLogThread("请求的接口地址－>", url + "请求的参数－>" + requestBody);

            // 发起HTTP POST请求
            String bs = NetUtil.httpPost(url, requestBody);

            MOABaseAction.writeLogThread("请求接口返回数据－>", bs);

            JsonObject returnJsonObject = null;
            Log.i("bs", bs);

            if (bs != null) {

                returnJsonObject = new JsonParser().parse(bs).getAsJsonObject();

            }

            return returnJsonObject;

        } catch (Exception e) {
            e.printStackTrace();
        }
        return null;
    }
#### 四. 发起Post请求
    public static String httpPost(String url, String body) {
        String bs = null;

        try {
            URL e = new URL(url);
            HttpURLConnection conn = (HttpURLConnection)e.openConnection();
            conn.setDoInput(true);
            conn.setDoOutput(true);
            conn.setReadTimeout(20000);
            conn.setConnectTimeout(20000);
            conn.setUseCaches(false);
            conn.setRequestMethod("POST");
            conn.setRequestProperty("Content-Type", "application/octet-stream");
            DataOutputStream outStream = new DataOutputStream(conn.getOutputStream());
            outStream.write(body.toString().getBytes());
            outStream.flush();
            if(conn.getResponseCode() == 200) {
                InputStream in = conn.getInputStream();
                ByteArrayOutputStream out = new ByteArrayOutputStream();
                byte[] buffer = new byte[256];

                int n;
                while((n = in.read(buffer)) >= 0) {
                    out.write(buffer, 0, n);
                }

                byte[] b = out.toByteArray();
                in.close();
                bs = new String(b);
            }

            outStream.close();
            conn.disconnect();
        } catch (IOException var11) {
            var11.printStackTrace();
        }

        return bs;
    }