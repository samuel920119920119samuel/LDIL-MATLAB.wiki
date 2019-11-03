# Background Knowledge
## 802.11
* [802.11-2009 standard](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=5307322) (p.50)
* [about frequency spacing](https://github.com/dhalperi/linux-80211n-csitool-supplementary/issues/195)
* [about central frequency](https://zh.wikipedia.org/wiki/WLAN%E4%BF%A1%E9%81%93%E5%88%97%E8%A1%A8)
## CSI
* [通道信息的获取和应用](https://blog.csdn.net/rookiew/article/details/51441071)
## Indoor localization
* [基于稀疏表示的 CSI 室内定位方法](http://www.jos.org.cn/jos/ch/reader/create_pdf.aspx?file_no=16003&journal_id=jos)
* [Assessing Device-Free Passive Localization with a Single Access Point](https://ieeexplore.ieee.org/document/7588892/)
    * Using RSSI to localize
* [Pilot](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6681593)
    * Using CSI but previous method
* [CSI-based Fingerprinting for Indoor Localization: A Deep Learning Approach](https://arxiv.org/pdf/1603.07080.pdf)
    * ML Version
* [Wi-Vi](http://people.csail.mit.edu/fadel/papers/wivi-paper.pdf)
    * [Wi-Vi News1](http://rfcapture.csail.mit.edu)
    * [Wi-Vi News2](https://www.cbsnews.com/news/mit-researchers-invent-wireless-x-ray-vision-project-emerald/)
    * [Wi-Vi Slides](https://www.slideshare.net/liju_thomas/wi-vi-technology)
    * [GNU Radio Chinese Tutorial](http://www.ettus.com.cn/peixun/27/#h12)
    * [GNU Radio Tutorials](https://files.ettus.com/tutorials/labs/Lab_1-5.pdf)
* [SAIL](https://www.sigmobile.org/mobisys/2014/pdfMainConference/sys284-mariakakisP.pdf)
## MATLAB
### Commom problems when using MATLAB
* [Can't start MALTAB](https://www.mathworks.com/matlabcentral/answers/98599-why-will-matlab-not-start-up-properly-on-my-linux-or-unix-based-system)
* Make sure the user who run MATLAB has the username in MATLAB setting (It will be asked when installing MATLAB) 
### Coding Part
* [Matlab GA](https://www.mathworks.com/discovery/genetic-algorithm.html)
* [Matlab find Local minimum](https://www.mathworks.com/help/gads/examples/hybrid-scheme-in-the-genetic-algorithm.html)
* [Open source Gradient Descent Library](https://github.com/hiroyuki-kasai/GDLibrary)
    * MATLAB doesn't provide the GD library
* [CSI preprocessing](http://xinqiu.me/2016/03/12/csi-start/)
    * The unit in essay is dBm but the unit in CSI Tool is dB
    * This article provides a way that can convert to dBm but we're not sure if it is correct (at least the result change to negative just same as essay) 
    * We didn't use it in our implementaion