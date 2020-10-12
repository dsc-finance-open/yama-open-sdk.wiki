## 新车估价
```
        NewCarEvaluationRequest request = new NewCarEvaluationRequest();
        request.setCityCode("659000");
        request.setCityCodeSource("CG");
        request.setModelCode("277286");
        request.setModelCodeSource("DYCW");
        request.setDate("2020-09-28");

        OpenClient client = new OpenClient(Environment.PROD,"","");
        OpenResponseResult<NewCarEvaluationResponse> response = client.execute(request);
```


## 二手车估价(根据车型code)



## 二手车估价(根据vin码) 