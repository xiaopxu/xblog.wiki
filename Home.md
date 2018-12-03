# test

| 字段  | 字段 1| 类型 | 描述 | 必填 |备注 |
| recordId || string | 随访记录表ID | Y |  |
| recordTitle || string | 随访记录表名 | Y |  |
| usernickname || string | 患者昵称 | Y |  |
| userId || string | 患者ID | Y |  |
| doctornickname || string | 医生昵称 | Y |  |
| doctorId || string | 医生ID | Y |  |
| illname || string | 疾病名 | Y |  |
|/2.illTypes | name | string | 疾病类型名 | Y |  |
| illTypeId | string | 疾病类型ID | Y |  |
|/2.symptoms | name | string | 症状名 | Y |  |
| symptomId | string | 症状ID | Y |  |
| signHeight || float | 体征身高 | Y |  |
| signWeight || float | 体征体重 | Y |  |
| signBMI || float | 体征BMI | Y | kg/m2  |
| signMBG || float | 体征血糖 | Y |  mmol/L |
| signHLipoprotein || float | 体征高密度脂蛋白 | Y | mmol/L  |
| signLLipoprotein| | float | 体征低密度脂蛋白 | Y | mmol/L  |
| suggestion| | string | 医生建议 | Y |  |
| date| | long long | 当前随访时间戳 | Y |  |
| nextdate| |  long long | 下次随访时间戳 | Y |  |

