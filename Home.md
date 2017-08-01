## 什么是TENCENT SOTER

TENCENT SOTER是一种生物认证标准，同时也是腾讯生物认证平台。TENCENT SOTER主要着眼于如何安全、高效并简单得使用你设备上的传感器进行鉴权——最重要，也是目前用到最多的就是指纹传感器。构建这样的一个平台和制定标准并不简单，但是不用担心，我们已经将几乎所有的准备工作全部完成，你所需的仅仅是少量的接入工作，即可快速完成安全的生物鉴权。



## 为什么要用TENCENT SOTER

这是一个好问题：既然已经有数亿Android设备已经拥有了指纹传感器，甚至Google在Android 6.0中添加了标准的指纹授权接口，为什么我们不能在安全敏感的场景中直接用这个接口呢？

此处对比下TENCENT SOTER与Android 6.0系统接口:

* 直接使用系统的指纹接口并不足够安全。如果仅仅使用FingerprintManager进行指纹鉴权，黑客会很容易在设备被root的前提下将整个授权过程劫持掉（比如，将指纹认证结果从false直接改为true，那么任何一个人都可以模仿你的指纹进行授权了）。当然，如果事先判断设备是否root然后决定是否可以使用指纹鉴权也并不安全——毕竟判断设备是否root也可能被劫持。
* 即使你用Crypto接口配合FingerprintManager一起使用（可以参考 [googlesample](https://github.com/googlesamples/android-FingerprintDialog)看下如何实现），整个授权过程依然不够安全。因为设备不一定有一个根密钥，这意味着当你要求系统生成一对用户指纹授权才能使用私钥的非对称密钥的时候，这个请求可能会被黑客挂钩子，然后黑客用自己的密钥替换掉你要生成的密钥。这之后你做的所有逻辑，比如签名或者解密等等，全部使用的是黑客的密钥，前面做的努力徒劳无功。
* 在Android 7.0中，Google要求手机厂商在设备中植入根密钥以避免上述风险。但是，这仍然是有漏洞的：根密钥并非一机一密，也就是说，其他手机可能拥有和你一模一样的密钥。那么，万一其中一台机器的密钥被破解（黑客破解自己的手机即可），那么将影响成千上万的其他机器。另外，这个根密钥同样要求你的手机出厂即是Android 7.0系统或以上，并且在在手机上有可用的Google Service。目前Android 7.0的市占率并不高，更别说大部分手机都是后期升级到7.0的了。
* 最重要的一点，如果使用系统指纹接口，你在授权的时候不知道用户使用了哪根手指进行授权。那么，你将永远不知道是不是你所希望的用户——一般而言，是注册这项服务的用户——授权了这个请求。知晓授权者为谁，这对于高安全性场景（如登录、支付等）非常重要。

因此为什么要用TENCENT SOTER的原因就很明显了：他能解决上述所有问题。

* 如果你的应用实现了全套的客户端、后台接口和逻辑，那么TENCENT SOTER非常安全，即使你的设备被root了也是如此。
* 如果该设备支持TENCENT SOTER，那么腾讯将会保证这部设备出厂即有一机一密的根密钥。所有的验证服务都由腾讯开放平台提供，该平台已经被时间验证了是稳定且可信的。
* 目前，已经有超过2.3亿部Android设备支持了TENCENT SOTER。并且最重要的是，**在几乎所有支持TENCENT SOTER的设备上进行微信指纹支付时，都使用了TENCENT SOTER标准相当长一段时间。这也证明了TENCENT SOTER本身是具备支付级别安全能力的标准和平台**。
* 每次授权之后，你可以知道用户使用了设备上哪根手指进行支付。这对于敏感的业务场景而言非常重要。
* 如果你对于Android系统中的FingerprintManager和Crypto相关接口很熟悉的话，你会发现对TENCENT SOTER非常熟悉：我们所有的实现都是使用的Android Framework中的接口，并且，我们没有增加一个公开接口来做这件事情。我们只是针对这些接口和厂商进行合作，进行了很强的安全加固。
* 你并不需要每次指纹认证都接入腾讯的后台。你的数据安全与隐私将会得到充分保证。
* 腾讯已经针对所有支持TENCENT SOTER的手机进行了严格的测试，也就意味着你不必担心手头这台支持TENCENT SOTER的设备的安全性是否可靠。
* TENCENT SOTER甚至支持了部分Android 5.1设备，比如vivo X6和OPPO R7，即使这些设备上完全没有Android标准指纹接口。

## TENCENT SOTER的原理是什么

你可以通过微信扫描下面的二维码关注TENCENT SOTER官方公众号，在这里你可以找到详细的原理说明和接入指引。如果你只是想了解TENCENT SOTER的原理，可以参考[这个链接](http://mp.weixin.qq.com/s/4BQulfFgVvanPSGOS92yiw)，或者是这个[更形象的解释](http://mp.weixin.qq.com/s/x27CDj0oJPg6gsH-mfq-8g)。

![qrcode_for_gh_6410b016e824_258](https://github.com/Tencent/soter/blob/master/markdown_res/qrcode_for_gh_6410b016e824_258.jpg)


TENCENT SOTER中，一共有三个级别的密钥：ATTK，App Secure Key(ASK)以及AuthKey。这些密钥都是RSA-2048的非对称密钥。

所有的密钥都在[TEE](https://en.wikipedia.org/wiki/Trusted_execution_environment)（一个独立于Android系统的安全环境，这也是TENCENT SOTER能解决root下手机认证的关键所在）中（或经过TEE安全密钥加密）安全保存。如果在TEE中保存或者安全密钥加密保证，除了数据所有者之外，没有人可以使用它。更重要的是，如果密钥是在TEE中生成的，所有人——包括密钥所有者——都无法得到密钥私钥（对非对称密钥而言），仅仅可以请求使用它。一句话总结，如果非对称密钥是在TEE内部生成的，即使设备被root，私钥也不会泄露。

* ATTK私钥在设备出厂之前就已经在TEE中生成，公钥被被厂商安全得传输到腾讯的TAM服务器，私钥则在TEE中安全存储。
![prepare_attk](https://github.com/Tencent/soter/blob/master/markdown_res/%E5%87%86%E5%A4%87%E6%A0%B9%E5%AF%86%E9%92%A5.gif)
* 第三方应用能且只能在TEE中生成唯一ASK（二级密钥）。一旦ASK被成功生成，私钥被存储在TEE中（或者更加准确地说，被TEE中安全密钥加密存储在手机sfs中，等同于存储在TEE中，即使手机被root了也是安全的）。公钥结构体（包含公钥信息以及其他辅助信息）导出的时候会自动带上ATTK对公钥数据的签名。应用开发者将公钥结构体以及ATTK对该结构体的签名通过微信开放平台接口（见接口文档）发送到TAM服务器认证公钥结构体合法性。如果合法，则第三方保存该结构体备用。
![prepare_attk](https://github.com/Tencent/soter/blob/master/markdown_res/%E5%87%86%E5%A4%87%E6%A0%B9%E5%AF%86%E9%92%A5.gif)
* 在所有的业务场景中，你应该生成一对AuthKey用于该场景指纹认证。AuthKey的生成过程与ASK类似——在TEE中生成，私钥在TEE中保存，公钥上传到服务器。不同的是，第三方应用应该自己检查AuthKey的合法性（实际上，我们真的不想知道你们的用户做了多少笔支付）。同时，生成AuthKey的时候，需要标记私钥只有在用户指纹授权之后才可以使用（正如Google在标准接口中定义的那样）。
![prepare_attk](https://github.com/Tencent/soter/blob/master/markdown_res/%E5%87%86%E5%A4%87%E6%A0%B9%E5%AF%86%E9%92%A5.gif)
* 在认证之前，应用需要先向自己的服务器请求一个挑战因子（通常是一个随机串）作为用于签名的对象。用户指纹授权之后，你将可以导出一个JSON结果，其中包含了你刚刚请求的挑战因子、用户使用了哪个手指（fid）以及其他设备信息，和这个JSON结果对应AuthKey的签名。之后，将他们发送到自己的服务器，自己使用之前存储的AuthKey公钥验签就好。其中，fid也是在TEE中自动读取并连同结果一起被签名的，也就是说，黑客是无法伪造。
![prepare_attk](https://github.com/Tencent/soter/blob/master/markdown_res/%E5%87%86%E5%A4%87%E6%A0%B9%E5%AF%86%E9%92%A5.gif)

下面是TENCENT SOTER的整体架构

![FD5DC4F4-B49B-4502-B2DE-836BB33B5627](https://github.com/Tencent/soter/blob/master/markdown_res/SoterFramework.png)

## 有多少设备已经支持TENCENT SOTER

截止2017年6月2日，已经有超过**2.3亿**设备支持了TENCENT SOTER。通过[这个网址](http://mp.weixin.qq.com/s/IRI-RCGsVB2WiPwUCGcytA)可以了解目前哪些厂商的哪些机型已经支持了TENCENT SOTER。

