对称密码算法：   
* ①分组密码算法（AES工作模式以及IV随机）   
  + 常见工作模式：   
		(Electronic Code Book，ECB)——安全性差，重放、替换攻击   
		(Cipher Block Chaining，CBC)——串行处理，需要初始向量   
		(Cipher FeedBack，CFB)——效率低，需要初始向量   
		(Cipher-based Message Authentication Code, CMAC)——消息认证服务场景   
		(Counter With CBC_MAC, CCM)——无限局域网加密标准模式   
		(Galois/Counter Mode, GCM)——高效低时延，光线接入   
		(XEX Tweakable Block Cipher with Ciphertext Stealing for AES, XTS-AES)——存储设备加密   
* ②流密码算法（IV随机）   
  + 常见工作模式：   
		(Output FeedBack，OFB)——不保证完整性，明文输入容错大   
		(Counter Mode，CTR)/(Integer Counter Mode, ICM)——并行处理效率高，不需要初始向量   
