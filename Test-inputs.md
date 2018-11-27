This is a list of inputs to test the character processing of the tool. You can also put some line breaks inbetween the characters to test if they will be removed.
*  `国國爱愛反對,共和}黨風格。混搭風格我爱你馬毌毌傳传伝，öän`
   *  Explanation:
      *  傳 is traditional Chinese, 传 is simplified and 伝 is Japanese
      *  爱 is "love" in simplified and 愛 is "love" in traditional Chinese
      *  国 is "country" in simplified and 國 is "country" in traditional Chinese
   *  Expected Result:
      *  All punctuation as well as `öän` should be removed
      *  In the end, there should be 23 characters left.
*  `Badminton yǔmáoqiú 羽毛球
	Softball lěiqiú 垒球
Baseball bàngqiú 棒球	Table Tennis pīngpāng qiú 乒乓球
Basketball lánqiú 篮球        	Volleyball páiqiú 排球
Football zúqiú 足球       	Tennis wǎngqiú 网球
Handball shǒuqiú 手球        	Beach volleyball shātān páiqiú 沙滩排球
Hockey qūgùnqiú 曲棍球        	 `
   *  Ball sports from https://www.hanbridgemandarin.com/article/daily-chinese-learning-tips/chinese-vocabulary-about-sports/