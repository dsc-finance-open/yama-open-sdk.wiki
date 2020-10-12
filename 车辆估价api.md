## 新车估价
```
        NewCarEvaluationRequest request = new NewCarEvaluationRequest();
        request.setCityCode("659000");
        request.setCityCodeSource("CG");
        request.setModelCode("277286");
        request.setModelCodeSource("DYCW");
        request.setDate("2020-09-28");

        OpenClient client = new OpenClient(Environment.PROD, "appKey", "appSecret");
        OpenResponseResult<NewCarEvaluationResponse> response = client.execute(request);
```


## 二手车估价(根据车型code)
```
        CarEvaluationRequest request = new CarEvaluationRequest();
        request.setCityCode("00002");
        request.setModelCode("1");
        request.setModelDomain("CHE300");
        request.setRegDate(DateUtils.parseDate("2019-10-01", new String[]{"yyyy-MM-dd"}));
        request.setMile(new BigDecimal("100"));

        OpenClient client = new OpenClient(Environment.PROD, "appKey", "appSecret");
        OpenResponseResult<CarEvaluationResponse> result = client.execute(request);
```


## 二手车估价(根据vin码) 
```
        CarEvaluationByVinRequest request = new CarEvaluationByVinRequest();
        request.setCityCode("330100");
        request.setVin("LB37522Z4KL050916");
        request.setRegisterDate(DateUtils.parseDate("2019-10-01", new String[]{"yyyy-MM-dd"}));
        request.setMile(new BigDecimal("5.2"));
        request.setExtraReturnPrices(true);
        request.setCheckAccident(false);

        OpenClient client = new OpenClient(Environment.PROD, "appKey", "appSecret");
        OpenResponseResult<CarEvaluationByVinResponse> result = client.execute(request);
```