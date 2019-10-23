如有需要，可以添加下面的QQ群，用于讨论TENCENT SOTER相关技术问题：

![qqgroup_qrcode](https://github.com/WeMobileDev/article/blob/master/assets/soter/SOTER%E4%BA%A4%E6%B5%81%E7%BE%A4%E7%BE%A4%E4%BA%8C%E7%BB%B4%E7%A0%81.png)

## 什么是TENCENT SOTER

TENCENT SOTER是一种生物认证标准，同时也是腾讯生物认证平台。TENCENT SOTER主要着眼于如何安全、高效并简单地使用你设备上的传感器进行鉴权——最重要，也是目前用到最多的就是指纹传感器。


## 为什么要用TENCENT SOTER

### 安全
这里可以对比下系统原生Android 6.0指纹接口和FIDO方案。

|        | **TENCENT SOTER**     | **Android Framework**       | **FIDO**               |
| ------ | --------------------- | --------------------------- | ---------------------- |
| 安全性    | 高（前后台支持，有产线生成一机一密根密钥） | 低（手机被root后易被破解，且无法准确检测root） | 高（前后台支持，有产线生成根密钥）      |
| 接入成本    | 较低（前端极轻量级sdk，后台无须集成sdk）         | 低（无需前后台sdk）                 | 高（部署复杂）                |
| 敏感业务可用 | 是（可获取本机指纹索引）          | 否(无法获取指纹在本机索引，有盗用风险)        | 是（可获取本机指纹索引）           |
| 用户隐私保护 | 好（**不会获取指纹图案**）       | 好（不会获取指纹图案）                 | 好（不会获取指纹图案）            |
| 商业隐私保护 | 好（验证无须请求到中心服务）        | \                           | 较差（需要每一笔验证都请求到中心验证服务器） |

* 如果你的应用实现了全套的客户端、后台接口和逻辑，那么TENCENT SOTER非常安全，即使你的设备被root了也是如此。
* 如果该设备支持TENCENT SOTER，那么腾讯将会保证这部设备出厂即有一机一密的设备根密钥。根密钥验证服务都由腾讯开放平台提供，该平台已经被时间验证了是稳定且可信的。
* 目前，已经有超过2.3亿部Android设备支持了TENCENT SOTER。并且最重要的是，**在几乎所有支持TENCENT SOTER的设备上进行微信指纹支付时，都使用了TENCENT SOTER标准相当长一段时间。这也证明了TENCENT SOTER本身是具备支付级别安全能力的标准和平台**。
* 每次授权之后，你可以知道用户使用了设备上哪根手指进行支付。这对于敏感的业务场景而言非常重要。
* 如果你对于Android系统中的FingerprintManager和Crypto相关接口很熟悉的话，你不会对TENCENT SOTER的客户端接口感到陌生：我们所有的实现都是使用的Android Framework中的接口，并且，我们没有增加一个公开接口来做这件事情。我们只是针对这些接口和厂商进行合作，进行了很强的安全加固。
* 你并不需要每次指纹认证都接入腾讯的后台。你的数据安全与隐私将会得到充分保证。
* 腾讯已经针对所有支持TENCENT SOTER的手机进行了严格的测试，也就意味着你不必担心手头这台支持TENCENT SOTER的设备的安全性是否可靠。

当然，作为应用开发者，并不是所有场景都要求极高安全性。对于这种情况，应用可以更加快速接入TENCENT SOTER，同时，对比与原生接口，也有两个明显优势：
* 支持部分Android L（Android 5.0、5.1）机型指纹认证
* 可以提供本次认证在本机上的指纹索引以区分手指

我们做到这些的前提是**不会以任何方式获取任何形式用户指纹图案或模板信息**，这也减少了用户使用TENCENT SOTER的疑虑。

## 有多少设备已经支持TENCENT SOTER

截止2017年6月2日，已经有超过**2.3亿**设备支持了TENCENT SOTER。通过[这个网址](http://mp.weixin.qq.com/s/IRI-RCGsVB2WiPwUCGcytA)可以了解目前哪些厂商的哪些机型已经支持了TENCENT SOTER。
2018年1月17日已支持机型如下（请搜索具体型号）：


|  品牌  |  机型  |
| :---: | :---: |
| HUAWEI | VTR-TL00 |
| vivo | vivo Xplay6 |
| Meizu | M721C |
| HUAWEI | FIG-TL00 |
| LeMobile | LEX850 |
| OPPO | CPH1913 |
| OPPO | RMX1811 |
| ZTE | ZTE A2020 Pro |
| Meizu | M1813 |
| YuLong | ivvi i3P-02 |
| HUAWEI | AGS2-W09HN |
| SUGAR | SUGAR F7 |
| OPPO | CPH1979 |
| Meizu | M685U |
| sirenyisheng | 20180206Q |
| ZUK | ZUK Z2151 |
| OPPO | OPPO R5111 |
| HUAWEI | YAL-TL00 |
| vivo | vivo V3Max+ L |
| HUAWEI | EVA-DL00 |
| HUAWEI | FAY-AL00 |
| HUAWEI | BLA-TL00 |
| HUAWEI | BAC-TL00 |
| asus | ASUS_X00GD |
| OnePlus | GM1920 |
| vivo | vivo V3Max+ |
| OPPO | CPH1893 |
| HTC | HTC U-3w |
| Hisense | HLTE310M |
| OPPO | OPPO R6061 |
| Foxconn | TA-1000 |
| HUAWEI | STF-TL10 |
| HUAWEI | SUE-AL10 |
| blackshark | AWM-A0 |
| vivo | vivo Y67L |
| Xiaomi | MI 8 Explorer Edition |
| Xiaomi | Mi A1 |
| GIONEE | GIONEE F6L |
| HUAWEI | ARE-AL00 |
| Meizu | Meizu S6 |
| HUAWEI | NEO-AL00 |
| HUAWEI | TAS-AN00 |
| ERENEBEN | EBEN 63009 |
| SUGAR | SUGAR S11 |
| alps | a0257 |
| samsung | SM-N9600 |
| TCL | FLASH3 |
| vivo | vivo PD1501BA |
| Xiaomi | MI 5s |
| HUAWEI | COR-AL10 |
| Meizu | M80 |
| smartisan | YQ6X1 |
| Everest | 8848 M5 |
| HUAWEI | SUE-AL00 |
| Lenovo | Lenovo L38012 |
| HUAWEI | LON-AL00-PD |
| GIONEE | GN8003L |
| OPPO | OPPO R9 Plust A |
| HUAWEI | CMR-AL19 |
| ivvi | ivvi i5m |
| GIONEE | GIONEE W919 |
| HMD Global | Nokia 9 |
| Meizu | Meizu 6T |
| Xiaomi | Redmi 8 |
| vivo | V1921T |
| vivo | vivo Z1 |
| Meizu | M685C |
| HUAWEI | HMA-L09 |
| HUAWEI | AMZ-AL00 |
| coolpad | COL-A0 |
| HUAWEI | PAN-AL00 |
| HTC | M850HTC 2Q4R300 |
| vivo | vivo 1725 |
| ZTE | ZTE A2019 Pro |
| ZTE | ZTE BV0870 |
| HUAWEI | FIG-AL10 |
| HUAWEI | CLT-TL00 |
| OPPO | CPH1887 |
| LENOVO | XT1662 |
| OPPO | PBCM10 |
| asus | ASUS_X018DC |
| OPPO | OPPO A39m |
| OPPO | PCET00 |
| OPPO | OPPO R9k |
| blackshark | DLT-H0 |
| LENOVO | Lenovo PB2-690M |
| Xiaomi | Redmi Note 7 Pro |
| HUAWEI | SUE-AL00 |
| Xiaomi | Redmi 7 |
| samsung | SM-G9608 |
| vivo | vivo PD1612 |
| AGM | AGM H1 |
| HUAWEI | SUE-AL00 |
| HMD Global | Nokia 3.1 Plus |
| vivo | V1914T |
| vivo | vivo X6Plus A |
| HUAWEI | PAN-AL00 |
| OnePlus | ONEPLUS A3000 |
| Xiaomi | MI9 SE BROWN EDITION |
| ZTE | ZTE A0722 |
| samsung | SM-G9508 |
| vivo | vivo V3 A |
| coolpad | pollux |
| Lenovo | L18011 |
| HTC | HTC_M10h |
| BlackBerry | BBB100-5 |
| Lenovo | L78051 |
| Meizu | PRO 7-H |
| OPPO | CPH1907 |
| HUAWEI | EML-AL00 |
| samsung | SM-C9000 |
| OnePlus | HD1907 |
| QUALCOMM | SDM670 for arm64 |
| vivo | vivo PD1524A |
| OPPO | PCHM30 |
| Lenovo | Lenovo L38041 |
| Everest | 8848 M4 |
| OPPO | RMX1805 |
| HUAWEI | CLT-AL01 |
| Lenovo | Lenovo L78051 |
| ZTE | ZTE B2017 |
| Lenovo | Lenovo K520 |
| HUAWEI | LON-AL00 |
| HUAWEI | LLD-AL20 |
| asus | ASUS_I001DA |
| HUAWEI | ARS-TL00 |
| vivo | vivo V3Max A |
| HUAWEI | PRA-AL00X |
| samsung | SM-G8870 |
| Lenovo | Lenovo L38111 |
| LENOVO | Lenovo PB2-670Y |
| Xiaomi | Redmi K20 Pro Premium Edition |
| OPPO | OPPO A59t |
| vivo | vivo 1819 |
| Meizu | M711C |
| OPPO | OPPO A73t |
| HUAWEI | BAH2-AL00 |
| HUAWEI | PAN-AL10 |
| samsung | SM-G8750 |
| vivo | vivo 1726 |
| HUAWEI | PRA-TL10 |
| HUAWEI | POT-AL00a |
| Meizu | M3 Max |
| GIONEE | GIONEE GN5007L |
| HUAWEI | ELE-AL00 |
| OPPO | PAAM00 |
| HUAWEI | MAR-AL00 |
| OPPO | CPH1879 |
| Lenovo | Lenovo L78121 |
| GIONEE | GIONEE M7L |
| realme | RMX1991 |
| vivo | vivo V3L |
| OPPO | OPPO A59s |
| vivo | vivo 1818 |
| LENOVO | Lenovo PB2-690N |
| HUAWEI | GLK-AL00 |
| HUAWEI | SEA-TL00 |
| smartisan | SM919 |
| Xiaomi | Mi MIX 2 |
| samsung | SM-G9300 |
| Xiaomi | Mi MIX 3 5G |
| HUAWEI | SPR-AL00 |
| Meizu | M5s |
| Meizu | M6T |
| HUAWEI | RVL-AL09 |
| coolpad | POL-T0 |
| Xiaomi | MI 9 Explorer Edition |
| realme | RMX1992 |
| alps | m9257 |
| HUAWEI | HRY-AL00a |
| Meizu | 15 Lite |
| ZTE | ZTE V0840 |
| samsung | SM-G9650 |
| Xiaomi | Redmi 6 Pro |
| motorola | XT1929-15 |
| Xiaomi | MI 9 |
| HUAWEI | INE-AL00 |
| OPPO | OPPO A77 |
| samsung | SM-A2070 |
| HUAWEI | JKM-AL00b |
| Xiaomi | MI 8 Lite |
| samsung | SM-M3070 |
| meizu | meizu 16Xs |
| samsung | SM-A3058 |
| LeMobile | LEX950 |
| HUAWEI | COL-AL00 |
| HUAWEI | RLI-AN00 |
| vivo | vivo X20Plus A |
| HUAWEI | VOG-TL00 |
| Meizu | M621C |
| asus | ASUS_I001DB |
| HUAWEI | LLD-AL10 |
| BDS | BDS2 Plus |
| vivo | vivo Y75A |
| ZTE | ZTE V1000 |
| HUAWEI | BKK-AL10 |
| Lenovo | Lenovo L58041 |
| vivo | vivo PD1523L |
| LGE | LG-H999-SOTER |
| Lenovo | Lenovo L38011 |
| Meizu | PRO 6s |
| asus | ASUS_X015D |
| OPPO | OPPO R5103 |
| Xiaomi | Mi Note 3 |
| samsung | SM-G9708 |
| HTC | HTC D10w |
| HMD Global | Nokia X7 |
| HUAWEI | CLT-AL00 |
| LENOVO | Lenovo PB2-670N |
| LeMobile | Le X820 |
| HMD Global | TA-1054 |
| HUAWEI | BAH2-W09 |
| OPPO | OPPO A57 |
| Coolpad | C107-9 |
| HUAWEI | CLT-TL00 |
| vivo | V1941A |
| YuLong | Coolpad A8-931 |
| HTC | HTC M10u |
| OPPO | OPPO A79 |
| nubia | NX907J |
| OPPO | OPPO A79kt |
| vivo | V1814T |
| smartisan | OD103 |
| vivo | vivo X21A |
| HUAWEI | KNT-AL20 |
| HMD Global Oy | TA-1000 |
| OPPO | PCCM00 |
| Meizu | 16th Plus |
| SUBOR | SUBOR 2019 |
| HUAWEI | HUAWEI NXT-CL00 |
| CMDC | CMCC M762 |
| HUAWEI | HLK-AL10 |
| HUAWEI | SUE-AL00 |
| vivo | V1824BA |
| OPPO | OPPO R9 Plustm A |
| vivo | vivo 1804 |
| HUAWEI | HMA-L29 |
| HMD Global | TA-1003 |
| HUAWEI | CLT-TL01 |
| HUAWEI | FLA-AL10 |
| ZTE | ZTE A0616 |
| HUAWEI | HMA-TL00 |
| HUAWEI | HWI-AL00 |
| Xiaomi | Redmi K20 Pro |
| asus | ASUS_Z01QD |
| HUAWEI | CLT-AL00 |
| vivo | vivo PD1619 |
| Le | Le X620 |
| HMD Global | Nokia X5 |
| OPPO | PBDM00 |
| vivo | V1831T |
| vivo | vivo NEX S |
| CMDC | CMCC M761 |
| HUAWEI | SUE-AL00 |
| HUAWEI | LLD-AL30 |
| vivo | vivo Z1i |
| vivo | vivo X9s Plus L |
| Xiaomi | Redmi 8 Pro |
| Coolpad | C105 |
| OPPO | OPPO R9t |
| OPPO | PCDT00 |
| HuiYT | HY-002 Plus |
| Xiaomi | MIX 2S Emerald Edition |
| OPPO | OPPO R11t |
| smartisan | YQ6X3 |
| HUAWEI | PAN-AL00 |
| HUAWEI | SUE-AL00 |
| HUAWEI | BKL-AL20 |
| samsung | SM-G9600 |
| HUAWEI | PAN-AL00 |
| HUAWEI | SUE-AL00 |
| samsung | SM-G9500 |
| vivo | vivo 1910 |
| HUAWEI | DUK-TL30 |
| LeMobile | Le X526 |
| HMD Global | Nokia X6 |
| OPPO | PCKT80 |
| vivo | V1919A |
| samsung | SM-G9350 |
| samsung | SM-A7050 |
| xthink | x1 |
| OPPO | PCKT00 |
| LeMobile | LEX650 |
| LeMobile | LEX722 |
| vivo | V1911A |
| vivo | vivo Xplay6L |
| ivvi | ivvi K5-T |
| OnePlus | GM1915 |
| vivo | V1936A |
| vivo | V1934A |
| vivo | vivo X6SPlus D |
| samsung | SM-C7010 |
| HUAWEI | BAC-AL00 |
| HUAWEI | CMR-W19 |
| HUAWEI | CLT-AL00 |
| OnePlus | HD1900 |
| HUAWEI | PAR-AL00 |
| HUAWEI | BND-TL10 |
| HUAWEI | AQM-TL00 |
| HUAWEI | BSA-AL00 |
| TCL | TCL 520 |
| Xiaomi | MI 8i |
| OPPO | OPPO R11s |
| TCL | 8080T |
| HTC | HTC 2Q55300 |
| vivo | vivo 1902 |
| alps | M682Q |
| GIONEE | GN9011 |
| samsung | SM-G9550 |
| HUAWEI | TAS-AL10 |
| OnePlus | ONEPLUS A6013 |
| ZTE | ZTE V1050 |
| OPPO | PBFM00 |
| HUAWEI | POT-AL10 |
| HUAWEI | EML-TL00 |
| AGM | AGM A9 ru |
| RAIN | RAIN A3003 |
| Meizu | M15 |
| Meitu | MP1713 |
| vivo | V1914A |
| vivo | vivo PD1501D |
| Coolpad | C103 |
| coolpad | C105 |
| vivo | V1829T |
| LENOVO | Lenovo K320t |
| vivo | vivo 1811 |
| HUAWEI | SUE-AL00 |
| OnePlus | HD1913 |
| HUAWEI | DUK-AL20 |
| LeMobile | LEX651 |
| SUGAR | SUGAR Y15 |
| OPPO | PBCT10 |
| LeMobile | LEX623 |
| GIONEE | GN9012 |
| HUAWEI | PIC-AL00 |
| HUAWEI | INE-TL00 |
| Meizu | M1 E |
| HUAWEI | TAS-AL00 |
| smartisan | DE106 |
| AGM | X2 SE |
| OnePlus | GM1913 |
| OPPO | OPPO A59st |
| Xiaomi | Redmi 5 Plus |
| HUAWEI | AGM A9 |
| Xiaomi | MI 9 ROY |
| SHARP | FS8010 |
| HUAWEI | VTR-TL00 |
| HUAWEI | STK-AL00 |
| LeMobile | Le X625 |
| Xiaomi | Redmi Note 8T |
| OPPO | OPPO R9s |
| HUAWEI | FLA-AL20 |
| Meizu | MX6 |
| LeMobile | LEX652 |
| vivo | V1921A |
| LeMobile | LEX622 |
| samsung | SM-C7100 |
| HUAWEI | HWI-AL00 |
| HUAWEI | ANE-AL00 |
| vivo | V1924A |
| vivo | V1836T |
| samsung | SM-G9308 |
| vivo | vivo 1904 |
| GIONEE | S9 |
| HUAWEI | DZH-TL00 |
| vivo | V1832A |
| Xiaomi | MI 5s Plus |
| vivo | V1934T |
| asus | ASUS_A001 |
| alps | evb6797_64_tee |
| alps | M1792L |
| vivo | V1916A |
| HUAWEI | LLD-AL20 |
| Hisense | HLTE700T |
| alps | a0255 |
| OPPO | OPPO A57t |
| HTC | HTC U12 life |
| HUAWEI | JSN-AL00 |
| samsung | SM-A9080 |
| HUAWEI | LON-AL00 |
| vivo | vivo Z3x |
| smartisan | ODIN105 |
| vivo | vivo Y85 |
| OPPO | PBBT00 |
| HUAWEI | Redmi 7 |
| Xiaomi | MIX 2S |
| HUAWEI | NEO-AL00 |
| HUAWEI | INE-AL00 |
| OnePlus | ONEPLUS A5000 |
| Coolpad | Coolpad C106 |
| Xiaomi | MI 8 UD |
| OPPO | OPPO R5113 |
| Xiaomi | Mi Note 2 |
| coolpad | civic |
| HUAWEI | BLA-TL00 |
| vivo | vivo PD1415A |
| ivvi | ivvi i5 |
| Xiaomi | MI MAX 2 |
| OnePlus | GM1911 |
| OPPO | OPPO A59m |
| TCL | TCL 598 |
| Coolpad | C123 |
| SHARP | FS8032 |
| Coolpad | CPA-931 |
| LENOVO | Lenovo PB2-670M |
| OPPO | OPPO A79t |
| vivo | vivo U3 |
| vivo | vivo X9i |
| OPPO | PCLM10 |
| HUAWEI | JKM-AL00a |
| Meizu | PRO 6 Plus |
| Lenovo | Lenovo L78031 |
| HUAWEI | SUE-AL00 |
| GIONEE | GIONEE F6 |
| HUAWEI | HMA-AL00 |
| OPPO | CPH1823 |
| OPPO | CPH1915 |
| OnePlus | GM1905 |
| OPPO | CPH1937 |
| Meizu | MEIZU M6 |
| HUAWEI | HUAWEI NXT-DL00 |
| OPPO | OPPO R9sPlus |
| Xiaomi | Redmi Note 5A |
| HUAWEI | EVR-AL00 |
| HUAWEI | LRA-AL00 |
| HUAWEI | HWI-TL00 |
| Meizu | M1612C |
| OPPO | CPH1955 |
| HUAWEI | HMA-AL00 |
| OPPO | OPPO R5131 |
| HUAWEI | COL-TL10 |
| OnePlus | ONEPLUS A6010 |
| vivo | vivo PD1516A |
| SUGAR | SUGAR F7 mini |
| koobee | koobee K10 |
| Meizu | Note9 |
| Xiaomi | ugg |
| vivo | vivo PD1523B |
| OPPO | PACM00 |
| motorola | XT1943-1 |
| alps | k57v1_dm_64_tee_fp |
| OPPO | OPPO R9skt |
| vivo | V1923T |
| LeMobile | Le X621 |
| asus | ASUS_Z01RD |
| HUAWEI | EML-TL00 |
| OPPO | PCKM00 |
| Xiaomi | Redmi Note 8 |
| ZTE | ZTE A2020N2 Pro |
| Xiaomi | ulysse |
| HUAWEI | HMA-L29 |
| HUAWEI | COL-TL00 |
| vivo | V1838A |
| motorola | XT1799-2 |
| samsung | SM-G8850 |
| HUAWEI | FIG-AL10 |
| OPPO | PBFT00 |
| HUAWEI | HLK-AL00 |
| HUAWEI | HUAWEI NXT-AL10 |
| vivo | vivo PD1415BA |
| Meizu | M712Q |
| SHARP | FS8015 |
| SUGAR | SUGAR C21 |
| HUAWEI | LLD-TL00 |
| Lenovo | Lenovo K520t |
| HUAWEI | PAN-AL10 |
| ZTE | Z999 |
| motorola | XT1635-03 |
| HUAWEI | CLT-AL01 |
| vivo | vivo Xplay5S |
| SUGAR | SUGAR F9 Pro |
| HUAWEI | BKL-AL20 |
| Hisense | HLTE510M |
| motorola | XT1799-1 |
| vivo | vivo X6SPlus L |
| Hisense | HLTE300T |
| HUAWEI | POT-TL00a |
| HUAWEI | ARE-TL00 |
| vivo | vivo Y79A |
| OPPO | CPH1938 |
| HUAWEI | STF-AL10 |
| samsung | SM-F9000 |
| vivo | vivo PD1523A |
| Lenovo | Lenovo L78071 |
| OPPO | PCHM10 |
| vivo | vivo PD1524L |
| HUAWEI | YAL-AL00 |
| HUAWEI | BND-TL10 |
| alps | MT6755 |
| GIONEE | M6SPlus |
| GIONEE | GIONEE S10BL |
| smartisan | OS103 |
| SUGAR | SUGAR F11 |
| AGM | AGM X2 |
| HUAWEI | PAR-AL00 |
| OPPO | CPH1919 |
| vivo | vivo X9s Plus |
| HUAWEI | EML-TL00 |
| HUAWEI | BND-AL00 |
| Xiaomi | MI MAX 3 |
| ZTE | ZTE V890 |
| OPPO | OPPO R9m |
| Xiaomi | Redmi Note 8 Pro |
| Meizu | M612C |
| HUAWEI | PAN-AL00 |
| LeMobile | LeWechatTest |
| vivo | V1901T |
| HUAWEI | BKL-AL00 |
| realme | RMX1921 |
| Xiaomi | MIX 2S ART |
| OPPO | CPH1809 |
| LeMobile | LEX659 |
| coolpad | C105-9 |
| vivo | vivo X6Plus D |
| AGM | AGM X1 |
| HUAWEI | EVR-TL00 |
| HUAWEI | CLT-TL00 |
| HUAWEI | FAY-AL00 |
| OPPO | PCAM00 |
| HUAWEI | PIC-TL00 |
| ZTE | ZTE A0622 |
| SHARP | FS8018 |
| HUAWEI | JSN-AL00a |
| blackshark | DLT-A0 |
| Hisense | HLTE501N |
| vivo | vivo PD1635 |
| OPPO | RMX1807 |
| HUAWEI | EVA-TL00 |
| Xiaomi | Mi9 Pro 5G |
| nubia | NX627J |
| vivo | V1907T |
| nubia | NX616J |
| Lenovo | L38111 |
| HUAWEI | BAH2-AL10 |
| Hisense | Hisense E77M |
| nubia | NX589J |
| Xiaomi | MI 9 Transparent Edition |
| nubia | NX543J |
| OPPO | OPPO R9km |
| HUAWEI | BKL-AL20 |
| Coolpad | VCR-A0 |
| Lenovo | L38082 |
| HTC | HTC 2Q551 |
| AGM | AGM X3 |
| OPPO | PCDM10 |
| HUAWEI | HWI-AL00 |
| alps | m1793 |
| OPPO | RMX1801 |
| Xiaomi | Redmi K20 |
| meizu | meizu M10 |
| ZTE | ZTE A0620 |
| Xiaomi | MI PAD 4 |
| Meizu | meizu M8 |
| vivo | V1829A |
| HUAWEI | PAN-AL10 |
| YuLong | ivvi i3-01 |
| imoo | C1 |
| OPPO | CPH1978 |
| vivo | V1838A |
| imoo | C2m |
| HUAWEI | VKY-AL00 |
| HUAWEI | COL-AL10 |
| ZTE | ZTE BV0810 |
| vivo | vivo X6S |
| samsung | SM-G6200 |
| nubia | NX629J |
| asus | ASUS_Z01HDA |
| ZTE | ZTE BV0850 |
| koobee | koobee S15 |
| HUAWEI | FLA-TL10 |
| OPPO | PBCM30 |
| GIONEE | S10BL |
| samsung | SM-N9608 |
| HUAWEI | BKL-TL10 |
| HUAWEI | CMR-AL09 |
| vivo | vivo PD1610 |
| blackshark | SKR-H0 |
| OPPO | OPPO R6027 |
| OPPO | PCAT10 |
| SUGAR | SUGAR F7 mini |
| GIONEE | GIONEE S11 |
| HUAWEI | TAS-L29 |
| Hisense | HLTE226T |
| HUAWEI | SUE-AL00P |
| Xiaomi | Jason |
| HUAWEI | KNT-TL10 |
| HUAWEI | ANE-TL00 |
| OPPO | RMX1803 |
| HUAWEI | MHA-AL00 |
| Meizu | meizu note8 |
| vivo | vivo X9s |
| OPPO | OPPO A39t |
| OEM | MP1801 |
| HUAWEI | EVR-TL00 |
| nubia | NX569J |
| HUAWEI | LLD-TL10 |
| OPPO | PCKM80 |
| Hisense | Hisense A2 |
| Test | Test |
| HTC | HTC 10 |
| OPPO | CPH1976 |
| nubia | NX563J |
| vivo | V1836A |
| ZUK | ZUK Z2122 |
| vivo | vivo V3Max |
| vivo | V1930T |
| Meizu | Meizu M6s |
| nubia | NX612J |
| HUAWEI | SCM-AL09 |
| vivo | V1809A |
| OPPO | OPPO R6021 |
| Xiaomi | Mi 9T |
| HUAWEI | SUE-AL00 |
| imoo | imoo C2m |
| HUAWEI | SUE-AL00 |
| smartisan | ODIN101 |
| vivo | vivo Y89 |
| HUAWEI | AMZ-AN00 |
| vivo | vivo PD1415D |
| ivvi | ivvi K5 |
| vivo | V1941T |
| OPPO | CPH1931 |
| coolpad | CVC-M0 |
| Hisense | HLTE510T |
| GIONEE | GIONEE GN5007 |
| TCL | TCL-550 |
| OPPO | PAAT00 |
| GIONEE | GN8002 |
| HUAWEI | TAS-L09 |
| HUAWEI | VTR-AL00 |
| Xiaomi | MI 9 SE |
| GIONEE | S10B |
| vivo | vivo Y67 |
| nubia | NX609J |
| vivo | vivo X7Plus |
| HUAWEI | COL-TL00 |
| HUAWEI | AGS2-AL00HN |
| vivo | vivo X6SPlus |
| HUAWEI | EVR-AN00 |
| nubia | NX569H |
| OPPO | CPH1910 |
| GIONEE | F5L |
| INONE | Lenovo L38082 |
| vivo | V1936T |
| GIONEE | GIONEE S10 |
| HUAWEI | COR-TL10 |
| samsung | SM-A6050 |
| GIONEE | GN8003 |
| Xiaomi | Redmi Note 7​ |
| vivo | vivo NEX A |
| vivo | vivo X21UD A |
| TCL | TCL 580 |
| Meizu | M1822 |
| GIONEE | GIONEE M7Plus |
| OPPO | CPH1881 |
| SUGAR | SUGAR F9 |
| HUAWEI | FRD-AL10 |
| HUAWEI | EML-AL00 |
| HUAWEI | VCE-AL00 |
| HUAWEI | DUK-TL30 |
| OPPO | PCCT00 |
| Xiaomi | MI 5X |
| OPPO | OPPO R9sPlust |
| OPPO | CPH1911 |
| OPPO | CPH1933 |
| OPPO | OPPO R9 Plus A |
| OPPO | TENCENT_MAC_1234 |
| OPPO | CPH1951 |
| blackshark | SKW-H0 |
| Hisense | HLTE200M |
| HUAWEI | FIG-TL10 |
| vivo | V1818A |
| HUAWEI | EVA-AL00 |
| vivo | vivo X6Plus L |
| vivo | V1816A |
| OPPO | PBEM00 |
| ZUK | ZUK Z2121 |
| HUAWEI | HMA-TL00 |
| vivo | vivo PD1603A |
| OPPO | OPPO R9 |
| vivo | V1814A |
| HUAWEI | COR-TL10 |
| smartisan | SM901 |
| Hisense | HLTE720T |
| ivvi | SK5 |
| CMDC | CMCC-M860 |
| LENOVO | Lenovo P2c72 |
| samsung | SM-G8858 |
| OPPO | CPH1912 |
| smartisan | OE106 |
| HUAWEI | COL-AL10 |
| alps | m1792 |
| OPPO | OPPO R9st |
| alps | LEX652 |
| Hisense | Hisense F31 |
| HUAWEI | EVR-L29 |
| LeMobile | LEX727 |
| Meizu | M6 |
| OPPO | OPPO R11s Plus |
| OPPO | PCHT00 |
| OnePlus | HD1925 |
| OnePlus | HD1903 |
| OPPO | OPPO R6037 |
| HUAWEI | SHT-W09 |
| GIONEE | GIONEE S11S |
| vivo | vivo PD1616 |
| HUAWEI | FRD-DL00 |
| OPPO | CPH1825 |
| imoo | C2 |
| OPPO | PCAT00 |
| Hisense | Hisense E76 |
| MANN | MANN 8S |
| vivo | vivo X20A |
| coolpad | CVC-A0 |
| HUAWEI | STF-AL00 |
| OPPO | OPPO R9s Plus |
| HUAWEI | HUAWEI NXT-TL00 |
| OPPO | OPPO R9sk |
| TCL | TCL 580 |
| OPPO | OPPO R11 Pluskt |
| Xiaomi | MI 6X MIKU |
| HUAWEI | CLT-AL01 |
| vivo | vivo X21UD |
| HUAWEI | WAS-AL00 |
| HUAWEI | BKL-TL10 |
| Lenovo | Lenovo L78011 |
| OPPO | RMX1809 |
| meizu | 16s Pro |
| vivo | vivo 1906 |
| HUAWEI | CLT-TL01 |
| Hisense | HLTE227T |
| vivo | V1932T |
| HUAWEI | BSA-TL00 |
| HUAWEI | LLD-AL00 |
| Hisense | HITV512 |
| HUAWEI | RVL-AL09 |
| OPPO | OPPO A39 |
| OPPO | OPPO R11st |
| nubia | NX617J |
| OPPO | PBDT00 |
| Xiaomi | centaur |
| Hisense | Hisense F31M |
| HUAWEI | BND-AL10 |
| LENOVO | PB2-670N |
| HUAWEI | JSN-TL00 |
| Xiaomi | MI CC 9 |
| vivo | V1813T |
| LeMobile | Le X520 |
| asus | ASUS_Z01FD |
| Coolpad | C106-7 |
| GIONEE | GN5005L |
| vivo | vivo X20Plus |
| motorola | XT1710-11 |
| vivo | vivo 1814 |
| HUAWEI | BKL-AL20 |
| HUAWEI | STF-TL10 |
| HUAWEI | ALP-AL00 |
| vivo | vivo X6D |
| LeMobile | LEX656 |
| smartisan | OS105 |
| HUAWEI | NEO-AL00 |
| HUAWEI | PAN-AL00 |
| vivo | vivo X9L |
| Xiaomi | MI 8 SE |
| HUAWEI | LLD-TL10 |
| OPPO | CPH1917 |
| nubia | NX551J |
| HUAWEI | AGS2-AL00HN |
| HUAWEI | PAN-AL00 |
| HUAWEI | SUE-AL00 |
| LeMobile | Le X822 |
| HMD Global Oy | TA-1003 |
| HUAWEI | PAR-AL00 |
| realme | RMX1973 |
| HUAWEI | PAN-AL00 |
| vivo | vivo Y69A |
| LeMobile | LEX657 |
| Realme | RMX1853 |
| HUAWEI | EML-AL00 |
| OPPO | OPPO A73 |
| vivo | vivo Y75s |
| Xiaomi | sagit |
| Meitu | MP1504 |
| vivo | vivo 1907 |
| Meitu | MP1718 |
| GIONEE | S9L |
| HUAWEI | VOG-L29 |
| HUAWEI | ANE-AL00 |
| YUFLY | KULIAO K10 |
| asus | ASUS_X00KD |
| QUALCOMM Yulong | GRA-M0 |
| OPPO | OPPO A77t |
| meizu | meizu note9 |
| SHARP | FS8016 |
| HMD Global | TA-1041 |
| HUAWEI | CLT-AL00l |
| alps | k55v1_64_tee |
| alps | m1621 |
| Xiaomi | MI 6 |
| HUAWEI | VOG-AL10 |
| HUAWEI | FIG-TL00 |
| ZTE | ZTE C2017 |
| HUAWEI | INE-TL00 |
| KONKA | KONKA_801 |
| HUAWEI | TAS-TL00 |
| Hisense | HLTE200T |
| HUAWEI | KNT-UL10 |
| samsung | SM-A6058 |
| HUAWEI | BLA-TL00 |
| OPPO | PBBM00 |
| vivo | vivo 1807 |
| Hisense | HLTE212T |
| HUAWEI | VKY-TL00 |
| HUAWEI | ALP-AL00 |
| nubia | NX549J |
| vivo | vivo PD1515BA |
| OPPO | CPH1969 |
| Xiaomi | Redmi Note 6 Pro |
| HUAWEI | FLA-AL20 |
| Xiaomi | oxygen |
| GOME | GOME 2018M29A |
| Xiaomi | MIX 3 |
| Xiaomi | Redmi Note 5 |
| HUAWEI | VCE-TL00 |
| HUAWEI | SUE-AL00 |
| koobee | koobee F2 |
| HUAWEI | HMA-L09 |
| vivo | vivo X6S A |
| HUAWEI | WAS-TL10 |
| CMDC | M836 |
| motorola | XT1941-2 |
| Xiaomi | MI 8 Pro |
| HTC | HTC M10h |
| HUAWEI | STK-TL00 |
| GIONEE | GIONEE S11SL |
| HUAWEI | SEA-TL10 |
| HUAWEI | LLD-AL10 |
| HUAWEI | VKY-AL00 |
| HUAWEI | ALP-TL00 |
| vivo | vivo PD1515A |
| motorola | XT1650-05 |
| OnePlus | ONEPLUS A6000 |
| OnePlus | GM1910 |
| vivo | vivo PD1524BA |
| Coolpad | C106-8 |
| Meizu | 16th |
| GIONEE | GIONEE S10C |
| Xiaomi | Redmi Note 5A Prime |
| OPPO | OPPO R11s Plust |
| OPPO | OPPO A59tm |
| Meitu | MP1605 |
| HUAWEI | BLA-AL00 |
| Lenovo | Lenovo L78032 |
| HUAWEI | ALP-AL00 |
| Xiaomi | Redmi Note 7 |
| smartisan | OD105 |
| shark | shark |
| HUAWEI | SPN-TL00 |
| OPPO | PCNM00 |
| GIONEE | GN8002S |
| vivo | vivo X9s L |
| Coolpad | Coolpad A9S-9 |
| vivo | V1930A |
| OPPO | PCGT00 |
| LeMobile | LEX726 |
| motorola | XT1924-9 |
| vivo | V1932A |
| HUAWEI | LLD-AL30 |
| RAIN | RAIN A3000 |
| GIONEE | GN5003 |
| Hisense | Hisense E76mini |
| nubia | BIOJUET_V9 |
| SHARP | FS8002 |
| vivo | vivo 1806 |
| Lenovo | Lenovo L38031 |
| alps | s2555 |
| Xiaomi | MI CC 9 Meitu Edition |
| GIONEE | S10 |
| realme | RMX1922 |
| HUAWEI | COR-AL00 |
| Meitu | MP1801 |
| motorola | XT1942-1 |
| Meitu | MP1512 |
| HUAWEI | SNE-AL00 |
| Coolpad | C106-6 |
| HUAWEI | BLA-AL00 |
| HUAWEI | RNE-AL00 |
| Coolpad | C107 |
| SUGAR | SUGAR C11 |
| samsung | SM-A9200 |
| OPPO | PBET00 |
| SAMSUNG | SM-C7010_CHN_CHC |
| LeMobile | Le X620 |
| Lenovo | Lenovo L78012 |
| LeMobile | LEX655 |
| HMD Global | Nokia X71 |
| vivo | vivo X7Plus L |
| OPPO | OPPO R11 Plust |
| Meitu | MP1603 |
| OnePlus | ONEPLUS A3010 |
| meizu | 16s |
| HUAWEI | VKY-TL00 |
| HUAWEI | MHA-TL00 |
| vivo | V1730EA |
| Hisense | Hisense A2M |
| HUAWEI | COR-AL00 |
| vivo | vivo X6L |
| OnePlus | GM1917 |
| LeMobile | LEX728 |
| HUAWEI | HLK-TL00 |
| GIONEE | GN5005 |
| OPPO | PCCM40 |
| LeMobile | Le X528 |
| Meizu | M3X |
| alps | koobee F2 |
| OPPO | TENCENT_MAC_123 |
| GIONEE | GIONEE S10L |
| OPPO | PCGM00 |
| Coolpad | POL-A0 |
| OPPO | OPPO R11 |
| xthink | 20180206Q |
| Hisense | Hisense A2T |
| LeMobile | LEX636 |
| HUAWEI | SEA-AL00 |
| HUAWEI | JKM-TL00 |
| HUAWEI | MAR-TL00 |
| HUAWEI | DZH-AL10 |
| HUAWEI | PAN-AL00 |
| OnePlus | GM1925 |
| vivo | vivo Xplay5L |
| OnePlus | GM1903 |
| HUAWEI | SPR-AL00 |
| GIONEE | GIONEE M7PlusL |
| Meitu | MP1711 |
| SUGAR | SUGAR S20 |
| LENOVO | Lenovo TB-X705M |
| HUAWEI | SUE-AL10 |
| HTC | HTC 2Q4D200 |
| vivo | V1813BT |
| vivo | V1731CA |
| OnePlus | HD1911 |
| vivo | vivo 1813 |
| OPPO | OPPO A59 |
| OPPO | PCDT10 |
| vivo | V1901A |
| Coolpad | C105-6 |
| vivo | vivo NEX |
| HUAWEI | BKK-TL00 |
| HUAWEI | KNT-AL10 |
| vivo | V1816T |
| samsung | SM-N9500 |
| samsung | SM-A5070 |
| Meitu | MP1710 |
| GIONEE | S9T |
| OnePlus | ONEPLUS A6003 |
| HUAWEI | BKL-TL10 |
| vivo | V1913A |
| SUGAR | SUGAR S30 |
| HUAWEI | ARS-AL00 |
| Coolpad | C106 |
| CMDC | M850 |
| HUAWEI | CMR-W09 |
| Xiaomi | MIX |
| OnePlus | HD1910 |
| TCL | TCL 530 |
| vivo | vivo X21i A |
| HUAWEI | LLD-AL20 |
| CMDC | CMCC M970 |
| ZTE | ZTE V0900 |
| HUAWEI | SPN-AL00 |
| HUAWEI | Nokia X71 |
| HUAWEI | ANE-TL00 |
| Meitu | MP1602 |
| ZTE | ZTE V0920 |
| HUAWEI | SUE-AL10 |
| vivo | vivo 1913 |
| Coolpad | C206 |
| HUAWEI | LLD-AL00 |
| IVVI | ivvi C5-T |
| YuLong | ivvi SK5 |
| vivo | vivo X20Plus UD |
| HUAWEI | TAH-AN00 |
| HUAWEI | GLK-TL00 |
| Meizu | PRO 7-S |
| OnePlus | GM1901 |
| vivo | vivo X6SPlus A |
| HUAWEI | FIG-AL00 |
| ZTE | ZTE V1010 |
| LeMobile | LEX725 |
| HUAWEI | ELE-TL00 |
| TCL | TCL 750 |
| Meitu | MP1611 |
| HUAWEI | PAN-AL00 |
| OnePlus | HD1901 |
| Meizu | M2 E |
| LeMobile | LEX663 |
| samsung | SM-A7070 |
| Coolpad | C105-8 |
| Xiaomi | MI PLAY |
| alps | m741 |
| vivo | V1838T |
| HUAWEI | FIG-TL10 |
| Blackberry | BBF100-4 |
| KONKA | KONKA-801 |
| vivo | V1832T |
| OPPO | PCEM00 |
| HUAWEI | SEA-AL10 |
| HUAWEI | BKL-AL00 |
| HUAWEI | JSN-AL00 |
| HUAWEI | POT-AL00 |
| Meitu | MP1701 |
| HUAWEI | FLA-AL10 |
| vivo | V1928A |
| HUAWEI | CLT-AL00l |
| HUAWEI | HRY-TL00T |
| Meizu | MEIZU E3 |
| vivo | vivo PD1501BD |
| HUAWEI | PAR-TL00 |
| XXX | OE106 |
| HUAWEI | PCT-TL10 |
| HUAWEI | COL-AL10 |
| vivo | V1923A |
| vivo | V1922A |
| Xiaomi | MIX 3 The Palace Museum Edition |
| Hisense | Hisense E77 |
| samsung | RMX1809 |
| HTC | HTC 2Q4R400 |
| HTC | HTC 2Q7A100 |
| TCL | TCL Y660 |
| vivo | vivo X20PlusA |
| HUAWEI | RVL-AL09 |
| vivo | vivo PD1602A |
| HUAWEI | YAL-AL50 |
| vivo | vivo 1805 |
| OPPO | OPPO A79k |
| Meizu | M5 Note |
| GIONEE | GIONEE S10B |
| HUAWEI | AQM-AL00 |
| motorola | XT1925-10 |
| LeMobile | Le X820 |
| HUAWEI | STF-AL10 |
| Hisense | HLTEM800 |
| smartisan | OC105 |
| ZTE | ZTE A2018 |
| samsung | C9-SRK-SOTERTEST |
| Xiaomi | MI MAX |
| Hisense | Hisense C20S |
| vivo | vivo Xplay5A |
| GIONEE | F5 |
| HUAWEI | AGS2-W09HN |
| Coolpad | C106-9 |
| OPPO | PBFM30 |
| samsung | SM-C5010 |
| halove | H2 Plus |
| Meizu | A680Q |
| OnePlus | GM1900 |
| vivo | vivo PD1603 |
| HTC | HTC U-1w |
| Xiaomi | MI PAD 4 PLUS |
| HUAWEI | SNE-AL00 |
| HUAWEI | BKK-AL00 |
| Meizu | meizu M8 lite |
| motorola | XT1965-6 |
| Lenovo | Lenovo L38021 |
| GIONEE | GIONEE S10CL |
| OPPO | PCDM00 |
| SMARTISAN | OD105 |
| SANY | Master 10 |
| HUAWEI | EVR-AL00 |
| alps | LEX650 |
| motorola | XT1789-05 |
| vivo | vivo X7L |
| OnePlus | HD1905 |
| samsung | SM-G9700 |
| OPPO | OPPO R6017 |
| Hisense | Hisense E77MINI |
| realme | RMX1993 |
| HUAWEI | COL-TL10 |
| coolpad | POL-A0 |
| Meizu | Meizu mblu S6 |
| alps | m1612 |
| Realme | RMX1851 |
| OPPO | OPPO R5102 |
| vivo | vivo V3Max+ A |
| HUAWEI | SUE-AL00 |
| LENOVO | Lenovo TB-X705F |
| GIONEE | S10CL |
| LeMobile | LEX720 |
| LENOVO | Lenovo PB2-690Y |
| ZTE | TL99 |
| TCL | TCL 950 |
| vivo | V1809T |
| GIONEE | GIONEE S11L |
| OPPO | OPPO R9 Plusm A |
| vivo | vivo X21i |
| vivo | vivo Y89A |
| HUAWEI | ALP-TL00 |
| LeMobile | LEX626 |
| Lenovo | Lenovo L79041 |
| vivo | vivo Y85A |
| OPPO | OPPO R11 Plusk |
| BlackBerry | BBB100-4 |
| HUAWEI | JSN-AL00a |
| OPPO | PCAM10 |
| HUAWEI | COL-AL00 |
| Totoro | Totoro |
| GIONEE | M2017 |
| Xiaomi | Mi 9 Lite |
| Meitu | MP1503 |
| HUAWEI | BKL-AL00 |
| HUAWEI | ALP-TL00 |
| vivo | vivo PD1524B |
| alps | m9690 |
| ZTE | ZTE A7190 |
| vivo | vivo X6A |
| HUAWEI | ANE-AL00 |
| meizu | 16T |
| HUAWEI | PCT-AL10 |
| samsung | SM-N9508 |
| PROTRULY | PROTRULY V11S |
| ZTE | ZTE BV0800 |
| HUAWEI | COR-AL10 |
| motorola | XT1662 |
| Hisense | Hisense F23 |
| OPPO | CPH1877 |
| HUAWEI | FIG-AL00 |
| BlackBerry | BBF100-4 |
| HUAWEI | MHA-AL00 |
| vivo | vivo PD1522A |
| Lenovo | Lenovo L58091 |
| OPPO | PCHM00 |
| HUAWEI | VOG-AL00 |
| HUAWEI | YAL-AL10 |
| Xiaomi | Redmi 6 |
| Lenovo | K350t |
| alps | m1611 |
| HUAWEI | PRA-AL00 |
| vivo | vivo V3M A |
| asus | ASUS_Z01MDA |
| Xiaomi | MIX 2 |
| HUAWEI | JSN-TL00 |
| HUAWEI | TNY-TL00 |
| Meizu | M712C |
| realme | RMX1971 |
| realme | RMX1931 |
| vivo | vivo PD1624 |
| Xiaomi | Redmi 5 |
| Hisense | HLTE310T |
| Xiaomi | tiffany |
| vivo | vivo PD1523BL |
| HUAWEI | FLA-TL10 |
| vivo | vivo Y67A |
| HUAWEI | ANE-TL00 |
| Xiaomi | Mi MIX 3 |
| samsung | SM-A3050 |
| HUAWEI | HWI-TL00 |
| Meitu | MP1709 |
| HUAWEI | HRY-TL00 |
| Xiaomi | Redmi S2 |
| samsung | SM-C7108 |
| nubia | NX531J |
| OPPO | CPH1909 |
| SHARP | FS8008 |
| Xiaomi | MI 8 |
| vivo | vivo X20 |
| Meizu | M611D |
| blackshark | G66T |
| OnePlus | ONEPLUS A3003 |
| OPPO | PCNT00 |
| asus | ASUS_Z016DA |
| samsung | SM-N9508 |
| OnePlus | ONEPLUS A5010 |
| meizu | Note9 |
| HUAWEI | VTR-AL00 |
| OPPO | OPPO R9tm |
| GIONEE | GIONEE M7 |
| Hisense | HLTE210M |
| Hisense | HLTE316T |
| SHARP | FS8009 |
| PPTV | PP5320 |
| Xiaomi | MI CC 9e |
| HUAWEI | PAR-AL00 |
| vivo | vivo X21 |
| HUAWEI | CLT-AL00 |
| Hisense | HLTE210T |
| Meizu | M682Q |
| HUAWEI | EVA-CL00 |
| vivo | vivo Y75 |
| OPPO | CPH1945 |
| OPPO | CPH1989 |
| HUAWEI | YAL-TL10 |
| HUAWEI | COL-TL10 |
| asus | ASUS_Z012DE |
| HUAWEI | BKL-AL00 |
| HUAWEI | JKM-AL00 |
| Meizu | meizu X8 |
| Xiaomi | Redmi Note 5 pro |
| koobee | koobee F2 Plus |
| OPPO | CPH1903 |
| LeMobile | LEX6520 |
| vivo | vivo X9Plus |
| OPPO | OPPO R6051 |
| Realme | RMX1901 |
| Hisense | HITV512C |
| ZTE | ZTE A2017 |
| HUAWEI | ARE-AL10 |
| vivo | vivo X7 |
| vivo | vivo V3Max L |
| vivo | vivo V3 |
| HUAWEI | VIE-AL10 |
| vivo | V1924T |
| Meizu | M6 Note |
| HUAWEI | HRY-AL00Ta |
| Meizu | m9597 |
| HUAWEI | ELE-L29 |
| HUAWEI | SCM-W09 |
| HUAWEI | STF-AL00 |
| HUAWEI | BND-AL00 |
| vivo | vivo PD1602 |
| HUAWEI | PAR-TL00 |
| Xiaomi | Mi MIX 2S |
| alps | S10 |
| vivo | V1913T |
| Meizu | 16 X |
| HTC | HTC X10t |
| OPPO | OPPO A39tm |
| HUAWEI | HWI-TL00 |
| OPPO | CPH1987 |
| blackshark | SKR-A0 |
| HUAWEI | PAN-AL00 |
| vivo | V1831A |
| HUAWEI | PAN-AL00 |
| Meizu | PRO 7 Plus |
| Meizu | 15 Plus |
| Meizu | M1816 |
| Meizu | M621C-S |
| OPPO | PCHT30 |
| HUAWEI | DUK-AL20 |
| OPPO | CPH1905 |
| HMD Global | Nokia 8 Sirocco |
| OPPO | PCHT10 |
| Realme | RMX1903 |
| vivo | V1922T |
| vivo | V1813BA |
| alps | lcsh8783_ttb_m |
| vivo | vivo X9 |
| smartisan | OC106 |
| SuperD | C1001 |
| blackshark | SKW-A0 |
| SMARTISAN | OD103 |
| HUAWEI | LLD-AL30 |
| nubia | NX608J |
| HUAWEI | PAN-AL00 |
| vivo | vivo Y79 |
| samsung | SM-A8050 |
| vivo | V1813A |
| AGM | AGM A9 |
| HUAWEI | BND-AL10 |
| SUGAR | SUGAR C8 |
| motorola | XT1710-08 |
| HUAWEI | YAL-TL50 |
| SUGAR | SUGAR S9 |
| nubia | NX619J |
| OPPO | CPH1941 |
| TCL | TCL V760 |
| HUAWEI | EML-AL00 |
| CMDC | M850A |
| OPPO | CPH1985 |
| FOODO | FOODO X10 |
| samsung | SM-N9500 |
| HUAWEI | FRD-AL00 |
| HUAWEI | TNY-AL00 |
| samsung | SM-W2019 |
| Hisense | Hisense F23M |
| OPPO | CPH1853 |
| nubia | NX575J |
| Hisense | HLTE500T |
| nubia | NX573J |
| samsung | SM-C9008 |
| SUGAR | SUGAR C9 |
| HUAWEI | BKL-TL10 |
| nubia | NX611J |
| OPPO | OPPO R6091 |
| vivo | vivo X9Plus L |
| HUAWEI | SHT-AL09 |
| HMD Global | Nokia 7 plus |
| vivo | V1824A |
| HUAWEI | EVR-L29 |
| YOTA | Y3 |
| ZUK | ZUK Z2131 |
| nubia | NX606J |
| samsung | SM-W2018 |
| HUAWEI | EVA-AL10 |
| nubia | NX591J |
| nubia | NX595J |
| HUAWEI | BLA-AL00 |
| HUAWEI | HRY-AL00T |
| Xiaomi | MI 6X |
| OPPO | PACT00 |
| OPPO | CPH1921 |
| Everes | 8848 M5 |
| OPPO | PCCT30 |
| Meizu | 15 |
| OPPO | CPH1943 |
| OPPO | CPH1983 |
| OPPO | OPPO R6103 |
| OPPO | OPPO R11 Plus |
| Xiaomi | POCOPHONE F1 |
| samsung | SM-A6060 |
| SuperD | C1004 |
| ZUK | ZUK Z2132 |
| OPPO | CPH1901 |
| OPPO | OPPO R9s Plust |
| Meizu | M1852 |
| Meizu | M5 |
| Coolpad | pollux |
| BIOJUET | BIOJUET_V9 |
| HUAWEI | HRY-AL00 |
| Hisense | Hisense E76MINIM |
