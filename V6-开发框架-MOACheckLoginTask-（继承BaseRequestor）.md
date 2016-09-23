
      public class MOACheckLoginTask extends BaseRequestor {

    public String loginId;

    public String psw;

    @Override
    public Object execute() {

        // 是否需要中间平台
        if (MOABaseInfo.needPlatform()) {
            return checkPlatform();
        } else {
            return checkLogin();
        }
    }

    /* 校验 中间平台 */
    private Object checkPlatform() {

        // 基本参数
        String deviceId         = MOABaseInfo.getAppDeviceId();     // 设备ID
        String userType         = MOABaseInfo.getUserType();        // 用户类型
        String interfaceFlag    = MOABaseInfo.getInterfaceFlag();   // 接口标识
        String appguid          = MOABaseInfo.getAppGuid();         // APPGuid


        String method    = "checkLoginInfo";                    // 接口名称
        String url       = MOABaseInfo.getPlatformWebservice(); // 接口地址（中间平台地址）
        String namespace = "http://server.service.axis2";       // 接口命名空间

        WebServiceUtilDAL ws = new WebServiceUtilDAL(url, method, namespace);

        // 接口参数
        ws.addProperty("IMEI",          deviceId);
        ws.addProperty("LoginId",       MOACommonAction.isLogin() ? MOABaseInfo.getUserLoginId() : loginId.trim());
        ws.addProperty("MobileVersion", MOABaseInfo.getMobileVersion());
        ws.addProperty("InterfaceFlag", interfaceFlag);
        ws.addProperty("appguid",       appguid);
        ws.addProperty("userType",      userType);
        ws.addProperty("VersionName",   MOABaseInfo.getAppVersionInfo());

        // 接口返回值
        String bs = ws.start();

        boolean isRequestOK = !StringHelp.getXMLAtt(bs, "EpointDataBody").equals("");

        if (isRequestOK) {

            MOAPlatformLoginModel model = new MOAPlatformLoginModel();

            String ReturnInfo           = StringHelp.getAttOut(bs,          "ReturnInfo");
            model.Status                = StringHelp.getXMLAtt(ReturnInfo,  "Status");
            model.Description           = StringHelp.getXMLAtt(ReturnInfo,  "Description");

            if (model.Status.toLowerCase().equals("true")) {

                String UserArea             = StringHelp.getXMLAtt(bs, "UserArea");

                model.BusinessWebServiceUrl = StringHelp.getXMLAtt(UserArea, "BusinessWebServiceUrl"); // 业务逻辑接口
                model.needHandwrite         = StringHelp.getXMLAtt(UserArea, "needHandwrite");         // 是否需要手写签批
                model.mqttServer            = StringHelp.getXMLAtt(UserArea, "mqttServer");            // MQTT推送服务地址

                // 本地缓存配置信息
                String handWriteValue       = model.needHandwrite.toLowerCase().equals("true") ? "1" : "0";

                FrmDBService.setConfigValue(MOAConfigKeys.WriteSign,         handWriteValue);
                FrmDBService.setConfigValue(MOAConfigKeys.MQTT_URI,          model.mqttServer);
                FrmDBService.setConfigValue(MOAConfigKeys.Interface_Address, model.BusinessWebServiceUrl);

                // 请求登录接口
                Object bsJson = checkLogin();

                if (bsJson == null) {
                    return null;
                } else {
                    return bsJson;
                }

            } else {
                return createPlatformMessageJson(model.Description);
            }
        }

        return null;
    }

    /* 拼接中间平台接口返回JSON */
    private JsonObject createPlatformMessageJson(String message) {

        JsonObject jsonObject = new JsonObject();

        JsonObject ReturnInfoJson = new JsonObject();
        ReturnInfoJson.addProperty("Code", "1");
        ReturnInfoJson.addProperty("Description", "");

        jsonObject.add("ReturnInfo", ReturnInfoJson);

        JsonObject BusinessInfoJson = new JsonObject();
        BusinessInfoJson.addProperty("Code", "0");
        BusinessInfoJson.addProperty("Description", message);
        jsonObject.add("BusinessInfo", BusinessInfoJson);
        return jsonObject;
    }

    /* 校验 登录 */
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
}
