## 查询品牌列表
```
        BrandQueryRequest brandQueryRequest = new BrandQueryRequest();
        OpenClient client = new OpenClient(Environment.TEST,"","");
        OpenResponseResult<List<BrandQueryResponse>> response = client.execute(brandQueryRequest);
```

## 根据品牌code查询车系列表
```
        SeriesQueryRequest seriesQueryRequest = new SeriesQueryRequest();
        seriesQueryRequest.setBrandCode("brand-30");
        OpenClient client = new OpenClient(Environment.TEST,"4dc2c7d61f8645b59c706a43df21c31b","a2e4f7b7d156468d9d8f9c011afb12da");
        OpenResponseResult<List<SeriesQueryResponse>> response = client.execute(seriesQueryRequest);

```

## 根据车系code查询车型列表
```
        ModelQueryRequest modelQueryRequest = new ModelQueryRequest();
        modelQueryRequest.setSeriesCode("series-50563");
        OpenClient client = new OpenClient(Environment.TEST,"","");
        OpenResponseResult<List<ModelQueryResponse>> response = client.execute(modelQueryRequest);
```

## 根据车系code获取车型核心参数

```
        ModelConfigQueryRequest modelConfigQueryRequest = new ModelConfigQueryRequest();
        modelConfigQueryRequest.setModelCode("203814");
        OpenClient client = new OpenClient(Environment.TEST,"","");
        OpenResponseResult<ModelConfigQueryResponse> response = client.execute(modelConfigQueryRequest);
```

## 搜车车型code转第三方车型code
```
        ModelConfigQueryRequest modelConfigQueryRequest = new ModelConfigQueryRequest();
        modelConfigQueryRequest.setModelCode("203814");
        OpenClient client = new OpenClient(Environment.TEST,"","");
        OpenResponseResult<ModelConfigQueryResponse> response = client.execute(modelConfigQueryRequest);
```

## 第三方车型code转搜车车型code
```
        ModelCodeQueryRequest modelCodeQueryRequest = new ModelCodeQueryRequest();
        modelCodeQueryRequest.setModelCode("203814");
        modelCodeQueryRequest.setModelDomain("IAUTOS");
        OpenClient client = new OpenClient(Environment.TEST,"","");
        OpenResponseResult<String> response = client.execute(modelCodeQueryRequest);
```

## ModelDomain列表
	at com.alibaba.dubbo.rpc.proxy.javassist.JavassistProxyFactory$1.doInvoke(JavassistProxyFactory.java:47)
 搜车: SOUCHE,
 第一车网: IAUTOS,
 车行168: CHEHANG168,
 广汇域: GUANGHUI,
 金陵: JINLING,
 汽车之家: CHE168,
 精真估: JINGZHENGU,
 懂车帝app: DONGCHEDIAPP,
 天猫域: TMALL,
 58: COM58,
 车300: CHE300,
 淘宝网: TAOBAO,
 欧尚: OUSHANG,
 三环: SANHUAN,
 淘车网: TAOCHE,
 上海大众: SHDAZHONG,
 99车圈: COM99,
 盈众: YINGZHONG,
 世腾: SHITENG,
 易车网: YICHE,
 鸿粤: HONGYUE,
 瓜子: GUAZI,
 新浪: SINA,
 车16888: COM16888,
 车易拍: CHEYIPAI,
 力洋: LIYANG,