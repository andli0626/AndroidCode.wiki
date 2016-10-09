#### 发起接口请求
    
    /* 请求接口 获取列表数据 */
    private void getdata() {

        if (CurrentPageIndex == 1) {
            if (!isRefresh) {
                showLoading();
            }
            if (lv.getFooterViewsCount() > 0) {
                lv.removeFooterView(footLoadView);
            }
        }

        FXBJXTAction.getInfoManageList(KeyWord, ReportStatus, ReportType, Infodate, EndDate, PageSize + "", CurrentPageIndex + "", new BaseRequestor.RefreshHandler() {

            @Override
            public void refresh(Object o) {

                hideLoading();
                srl.setRefreshing(false);

                if (MOACommonAction.checkReturn(o, true, getContext())) {

                    List<InfoManageModel> temp = FXCommonAction.getListDataFromJson(o, InfoManageModel.class, "List", "Info");
                    if (CurrentPageIndex == 1) {
                        list.clear();
                    }
                    if (list.size() < PageSize * CurrentPageIndex) {
                        if (lv.getFooterViewsCount() > 0) {
                            lv.removeFooterView(footLoadView);
                        }
                    } else {
                        if (lv.getFooterViewsCount() < 1) {
                            lv.addFooterView(footLoadView);
                        }
                    }

                    list.addAll(temp);
                    adapter.notifyDataSetChanged();
                }
            }
        });
    }
#### 统一逻辑处理类Action
    public class FXBJXTAction {
    public static void getInfoManageList(String KeyWord, String ReportStatus, String ReportType, String InfoDate, String EndDate, String PageSize, String CurrentPageIndex, BaseRequestor.RefreshHandler refreshHandler) {
        GetInfoManageListTask task = new GetInfoManageListTask();
        task.KeyWord            = KeyWord;
        task.CurrentPageIndex   = CurrentPageIndex;
        task.endDate            = EndDate;
        task.PageSize           = PageSize;
        task.ReportStatus       = ReportStatus;
        task.ReportType         = ReportType;
        task.InfoDate           = InfoDate;
        task.refreshHandler     = refreshHandler;
        task.start();
    }
    }
#### 接口请求Task类，继承BaseRequestor
    public class GetInfoManageListTask extends BaseRequestor {

    public String ReportStatus;
    public String CurrentPageIndex;
    public String ReportType;
    public String InfoDate;
    public String PageSize;
    public String endDate;
    public String KeyWord;
    public String StartDate;

    @Override
    public Object execute() {

        JsonObject paras = new JsonObject();
        paras.addProperty("UserGuid"        , FrmDBService.getConfigValue(MOAConfigKeys.UserGuid));
        paras.addProperty("ReportStatus"    , ReportStatus);
        paras.addProperty("CurrentPageIndex", CurrentPageIndex);
        paras.addProperty("ReportType"      , ReportType);
        paras.addProperty("InfoDate"        , InfoDate);
        paras.addProperty("PageSize"        , PageSize);
        paras.addProperty("EndDate"         , endDate);
        paras.addProperty("StartDate"       , InfoDate);
        paras.addProperty("KeyWord"         , KeyWord);

        Object obj = MOACommonAction.request(paras, "GetInfoManageList");

        return obj;
    }
    }

