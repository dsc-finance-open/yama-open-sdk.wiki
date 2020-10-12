## 行驶证查询
```
        DrivingPermitRequest driverLicenseRequest = new DrivingPermitRequest();
        driverLicenseRequest.setName("盛超杰");
        driverLicenseRequest.setIdCard("339005****0525**14");
        driverLicenseRequest.setLicenseNo("沪C003MR");
        OpenClient client = new OpenClient(Environment.PROD,"","");
        OpenResponseResult<DrivingPermitResponse> response = client.execute(driverLicenseRequest);
```

## 驾驶证查询

```
        DriverLicenseRequest driverLicenseRequest = new DriverLicenseRequest();
        driverLicenseRequest.setName("盛超杰");
        driverLicenseRequest.setIdCard("339005****0525**14");
        OpenClient client = new OpenClient(Environment.PROD,"","");
        OpenResponseResult<DriverLicenseResponse> response = client.execute(driverLicenseRequest);
```

## 驾驶证状态
| LicenseStatus | 驾驶证状态 |
| --- | --- |
| A | 正常 |
| B | 满分 |
| C | 转出 |
| D | 暂扣 |
| E | 撤销 |
| F | 吊销 |
| G | 注销 |
| H | 违法未处理 |
| I | 事故未处理 |
| J | 停止使用 |
| K | 协查 |
| L | 锁定 |
| SJK | 扣押 |
| SJM | 逾期未换证 |
| SJN | 延期换证 |
| SJP | 延期体检 |
| SJS | 逾期未审验 |
| SJT | 延期审验 |
| SJU | 扣留 |
| Z | 其他 |
| M | 逾期未换证 |
| N | 延期换证 |
| P | 延期体检 |
| S | 逾期未审验 |
| T | 延期审验 |
| U | 扣留 |

## 准驾车型
| LicenseClass | 准驾车型 |
| --- | --- |
| A1 | 大型客车 |
| A2 | 牵引车 |
| A3 | 城市公交车 |
| B1 | 中型客车 |
| B2 | 大型货车 |
| C1 | 小型汽车 |
| C2 | 小型自动挡汽车 |
| C3 | 低速载货汽车 |
| C4 | 三轮汽车 |
| D | 普通三轮摩托车 |
| E | 普通二轮摩托车 |
| F | 轻便摩托车 |
| M | 轻便自行机械车 |
| SJC1 | 安徽小型汽车 |

## 驾驶证种类
| LicenseType | 驾驶证种类 |
| --- | --- |
| A | 机动车驾驶证 |
| B | 拖拉机驾驶证 |
| C | 外国驾驶证 |
| D | 军队驾驶证 |
| E | 武警驾驶证 |
| F | 香港驾驶证 |
| G | 澳门驾驶证 |
| H | 台湾驾驶证 |
| SJ2 | 农机 |
| SJ5 | 无驾驶证 |
| Z | 其他 |
| SJC1 | 安徽驾驶证 |

## 号牌种类
| licensePlateType | 号牌种类 |
| --- | --- |
| 1 | 大型汽车 |
| 2 | 小型汽车 |
| 3 | 使馆汽车 |
| 4 | 领馆汽车 |
| 5 | 境外汽车 |
| 6 | 外籍汽车 |
| 7 | 两、三轮摩托车 |
| 8 | 轻便摩托车 |
| 9 | 使馆摩托车 |
| 10 | 新能源汽车 |
| 11 | 领馆摩托车 |
| 12 | 境外摩托车 |
| 13 | 外籍摩托车 |
| 14 | 农用运输车类 |
| 15 | 拖拉机 |
| 18 | 试验汽车 |
| 19 | 试验摩托车 |
| 20 | 临时入境汽车 |
| 21 | 临时入境摩托车 |
| 22 | 临时行驶车 |
| 23 | 警用汽车号牌 |
| 24 | 警用摩托车号牌 |
| 25 | 军用车辆号牌 |
| 26 | 武警车辆号牌 |
| 52 | 新能源车辆号牌 |
| 99 | 其他号牌 |
| SJ13 | 低速车 |
| SJ26 | 香港入出境车 |
| SJ27 | 澳门入出境车 |
| SJ41 | 无号牌 |

## 机动车状态
| vehicleStatus | 机动车状态 |
| --- | --- |
| A | 正常 |
| B | 转出 |
| C | 被盗抢 |
| D | 停驶 |
| E | 注销 |
| G | 违法未处理 |
| H | 海关监管 |
| I | 事故未处理 |
| J | 嫌疑车 |
| K | 查封 |
| L | 暂扣 |
| M | 强制注销 |
| N | 事故逃逸 |
| O | 锁定 |
| P | 达到报废标准公告牌证作废 |
| Q | 逾期未检验 |

## 分箱规则区间
| 返回值 | 分箱 | 释义(当前日期减去返回字段日期) |
| --- | --- | --- |
| A/-A | [0,30) | 30天内 |
| B/-B | [30,90) | 30天到90天，不包含90天 |
| C/-C | [90,180) | 90天到180天，不包含180天 |
| D/-D | [180,360) | 180天到360天，不包含360天 |
| E/-E | [360,720) | 360天到720天，不包含720天 |
| F/-F | [720,1800) | 720天到1800天，不包含1800天 |
| H/-H | [3600,) | 3600天以上 |