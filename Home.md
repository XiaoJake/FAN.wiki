完全注意力网络《FAN》，在分类、检测、分割多个CV任务上SOTA

最近的研究表明，视觉Transformer（VIT）对各种任务具有很强的鲁棒性。虽然这一特性部分归因于自注意机制，但仍缺乏系统的理解。在本文中，作者研究了自注意在学习鲁棒表征中的作用。

本文的研究受到视觉transformer中visual grouping的特性的推动，这表明自注意可以通过改进中级表征来提高稳健性。作者进一步提出了一系列全注意网络（FANs），通过整合注意通道处理设计来加强这一能力。作者在各种层次主干上全面验证了设计。

本文的模型在ImageNet-1k和ImageNet-C上达到了SOTA的87.1%的精度和35.8%的mCE，参数为76.8M。作者还展示了在两个下游任务中SOTA的准确性和鲁棒性：语义分割和目标检测。

https://mp.weixin.qq.com/s?__biz=MzIwMTE1NjQxMQ==&mid=2247596580&idx=1&sn=31632e10fe2cffad2e80e50b38a85362&chksm=96f10870a18681664fb452d28cf8c4b018ac3872bf5ca7e972680313891bde073a27d9a1a7ae&mpshare=1&scene=1&srcid=0601GXqEgL4mLur1Dk2qVWRT&sharer_sharetime=1654077630187&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.8.6027&platform=win#rd
