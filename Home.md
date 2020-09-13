       一文教会你如何写复杂业务代码-阿里云开发者社区             html, body { background-color: #f7f7f7; }   var GLOBAL\_CONFIG = { "wechat\_disable": false, "articleId": '712581', "uccCsrfToken": null, "weibohost": 'http://service.weibo.com/share/share.php?title=%E4%B8%80%E6%96%87%E6%95%99%E4%BC%9A%E4%BD%A0%E5%A6%82%E4%BD%95%E5%86%99%E5%A4%8D%E6%9D%82%E4%B8%9A%E5%8A%A1%E4%BB%A3%E7%A0%81%E4%BA%86%E8%A7%A3%E6%88%91%E7%9A%84%E4%BA%BA%E9%83%BD%E7%9F%A5%E9%81%93%EF%BC%8C%E6%88%91%E4%B8%80%E7%9B%B4%E5%9C%A8%E8%87%B4%E5%8A%9B%E4%BA%8E%E5%BA%94%E7%94%A8%E6%9E%B6%E6%9E%84%E5%92%8C%E4%BB%A3%E7%A0%81%E5%A4%8D%E6%9D%82%E5%BA%A6%E7%9A%84%E6%B2%BB%E7%90%86%E3%80%82%0D%0A%0D%0A%E8%BF%99%E4%B8%A4%E5%A4%A9%E5%9C%A8%E7%9C%8B%E9%9B%B6%E5%94%AE%E9%80%9A%E5%95%86%E5%93%81%E5%9F%9F%E7%9A%84%E4%BB%A3%E7%A0%81%E3%80%82%E9%9D%A2%E5%AF%B9%E9%9B%B6%E5%94%AE%E9%80%9A%E5%A6%82%E6%AD%A4%E5%A4%8D%E6%9D%82%E7%9A%84%E4%B8%9A%E5%8A%A1%E5%9C%BA%E6%99%AF%EF%BC%8C%E5%A6%82%E4%BD%95%E5%9C%A8%E6%9E%B6%E6%9E%84%E5%92%8C%E4%BB%A3%E7%A0%81%E5%B1%82%E9%9D%A2%E8%BF%9B%E8%A1%8C%E5%BA%94%E5%AF%B9%EF%BC%8C%E6%98%AF%E4%B8%80%E4%B8%AA%E6%96%B0%E8%AF%BE%E9%A2%98%E3%80%82%E9%92%88%E5%AF%B9%E8%AF%A5%E5%91%BD%E9%A2%98%EF%BC%8C%E6%88%91%E8%BF%9B%E8%A1%8C%E4%BA%86%E6%AF%94%E8%BE%83%E7%BB%86%E8%87%B4%E7%9A%84%E6%80%9D%E8%80%83%E5%92%8C%E7%A0%94%E7%A9%B6%E3%80%82&url=https%3A%2F%2Fdeveloper.aliyun.com%2Farticle%2F712581', "groupCode": 'ai', "uccDomain": 'https://ucc.aliyun.com', "csrf\_key": 'p\_csrf', "csrf\_val": '36301065-8489-4e32-a17b-4ad6522aa3fd', "groupInfo": {'allStarNum':null,'articleList':null,'contentNum':null,'currentUserIsJoin':null,'dingTalkQRCode':'https://ucc.alicdn.com/pic/developer-ecology/53408f26933649ff809904e5aea257a2.png','gmtCreate':'2019-05-27 11:25:37','gmtModified':'2020-05-22 16:38:34','groupBrief':'\\u4E86\\u89E3\\u884C\\u4E1A+\\u4EBA\\u5DE5\\u667A\\u80FD\\u6700\\u5148\\u8FDB\\u7684\\u6280\\u672F\\u548C\\u5B9E\\u8DF5\\uFF0C\\u53C2\\u4E0E\\u884C\\u4E1A+\\u4EBA\\u5DE5\\u667A\\u80FD\\u5B9E\\u8DF5\\u9879\\u76EE','groupCode':'ai','groupDesc':'\\u901A\\u8FC7\\u4F18\\u8D28\\u6280\\u672F\\u6587\\u7AE0\\u5185\\u5BB9\\uFF0C\\u9AD8\\u89C4\\u683C\\u7684\\u4EBA\\u5DE5\\u667A\\u80FD\\u7ADE\\u8D5B\\u6BD4\\u8D5B\\uFF0C\\u7EBF\\u4E0B\\u6D3B\\u52A8\\u6C99\\u9F99\\u5438\\u5F15\\u5F00\\u53D1\\u8005\\uFF0C\\u63D0\\u4F9B\\u4EBA\\u5DE5\\u667A\\u80FD\\u5B9E\\u8BAD\\u5DE5\\u5177\\u5E73\\u53F0\\u3001\\u4EBA\\u5DE5\\u667A\\u80FD\\u7B97\\u529B\\u6276\\u6301\\u8BA1\\u5212\\uFF0C\\u6A2A\\u5411\\u5728\\u673A\\u5668\\u7FFB\\u8BD1\\u3001\\u89C6\\u89C9\\u8BA1\\u7B97\\u3001\\u667A\\u80FD\\u8BED\\u97F3\\u4EA4\\u4E92\\u3001\\u673A\\u5668\\u5B66\\u4E60\\u7B49\\u6280\\u672F\\u9886\\u57DF\\u62D3\\u5C55\\u5F00\\u53D1\\u751F\\u6001\\uFF0C\\u7EB5\\u5411\\u57F9\\u517B\\u4EA4\\u901A\\u3001\\u5DE5\\u4E1A\\u3001\\u91D1\\u878D\\u3001\\u65B0\\u96F6\\u552E\\u7B49\\u5782\\u76F4\\u9886\\u57DF\\u5F00\\u53D1\\u751F\\u6001\\u3002','groupLogo':'https://ucc.alicdn.com/pic/developer-ecology/f3cb3a49590542218c2a132c7f934393.png','groupName':'\\u4EBA\\u5DE5\\u667A\\u80FD','groupType':'technology\_domain','join':false,'link':null,'moduleType':null,'ownerId':'162659','ownerName':'\\u5362\\u4F83','questionNum':null,'relatedObjectIds':null,'relatedTagCode':'de-3-100263,de-3-100051,de-3-100045,de-3-100042,de-3-100049,de-3-100036,de-3-100037,de-3-100038,de-3-100039,de-3-100040,de-3-100041,de-3-100043,de-3-100044,de-3-100046,de-3-100047,de-3-100048,de-3-100050,de-3-100052,de-3-100151,de-3-100152,de-3-100200,de-3-100229,de-3-100230,de-3-100231,de-3-100255,de-3-100202,de-special-3-ai','relatedTags':\[{'children':null,'tagBizCategory':null,'tagCode':'de-3-100263','tagLevel':3,'tagName':'\\u5DE5\\u4E1A\\u5927\\u8111'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100051','tagLevel':3,'tagName':'\\u6587\\u5B57\\u8BC6\\u522B'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100045','tagLevel':3,'tagName':'\\u6570\\u636E\\u6316\\u6398'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100042','tagLevel':3,'tagName':'\\u673A\\u5668\\u5B66\\u4E60/\\u6DF1\\u5EA6\\u5B66\\u4E60'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100049','tagLevel':3,'tagName':'\\u7B97\\u6CD5\\u6846\\u67B6/\\u5DE5\\u5177'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100036','tagLevel':3,'tagName':'\\u8BA1\\u7B97\\u673A\\u89C6\\u89C9'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100037','tagLevel':3,'tagName':'\\u56FE\\u5F62\\u5B66'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100038','tagLevel':3,'tagName':'vr&ar'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100039','tagLevel':3,'tagName':'\\u8BED\\u97F3\\u6280\\u672F'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100040','tagLevel':3,'tagName':'\\u81EA\\u7136\\u8BED\\u8A00\\u5904\\u7406'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100041','tagLevel':3,'tagName':'\\u7F16\\u89E3\\u7801'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100043','tagLevel':3,'tagName':'\\u4EBA\\u673A\\u4EA4\\u4E92'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100044','tagLevel':3,'tagName':'\\u751F\\u7269\\u8BA4\\u8BC1'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100046','tagLevel':3,'tagName':'\\u641C\\u7D22\\u63A8\\u8350'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100047','tagLevel':3,'tagName':'\\u77E5\\u8BC6\\u56FE\\u8C31'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100048','tagLevel':3,'tagName':'\\u51B3\\u7B56\\u667A\\u80FD'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100050','tagLevel':3,'tagName':'\\u4F9B\\u5E94\\u94FE'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100052','tagLevel':3,'tagName':'\\u4EBA\\u5DE5\\u667A\\u80FD'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100151','tagLevel':3,'tagName':'\\u57CE\\u5E02\\u5927\\u8111'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100152','tagLevel':3,'tagName':'\\u65B0\\u96F6\\u552E'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100200','tagLevel':3,'tagName':'x-deeplearning'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100229','tagLevel':3,'tagName':'Caffe'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100230','tagLevel':3,'tagName':'TensorFlow'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100231','tagLevel':3,'tagName':'PyTorch'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100255','tagLevel':3,'tagName':'\\u7B97\\u6CD5'},{'children':null,'tagBizCategory':null,'tagCode':'de-3-100202','tagLevel':3,'tagName':'TProfiler'},{'children':null,'tagBizCategory':null,'tagCode':'de-special-3-ai','tagLevel':3,'tagName':'\\u4EBA\\u5DE5\\u667A\\u80FD\\u9886\\u57DF\\u4E13\\u9879'}\],'status':0,'subscribeCount':null,'yunQiTeamId':null}, "articleRealGroupCode": 'notPublishSpecialGroup' };     

一文教会你如何写复杂业务代码-阿里云开发者社区
=======================

[开发者社区](/)\> [人工智能](/group/ai)\> 正文

一文教会你如何写复杂业务代码
==============

[ali-frank](/profile/zs6xuwva43ofy) 2019-08-05 30288浏览量

**简介：** 了解我的人都知道，我一直在致力于应用架构和代码复杂度的治理。 这两天在看零售通商品域的代码。面对零售通如此复杂的业务场景，如何在架构和代码层面进行应对，是一个新课题。针对该命题，我进行了比较细致的思考和研究。

了解我的人都知道，我一直在致力于应用架构和代码复杂度的治理。

这两天在看零售通商品域的代码。面对零售通如此复杂的业务场景，如何在架构和代码层面进行应对，是一个新课题。针对该命题，我进行了比较细致的思考和研究。结合实际的业务场景，我沉淀了一套“如何写复杂业务代码”的方法论，在此分享给大家。

我相信，同样的方法论可以复制到大部分复杂业务场景。

一个复杂业务的处理过程
===========

业务背景
----

简单的介绍下业务背景，零售通是给线下小店供货的B2B模式，我们希望通过数字化重构传统供应链渠道，提升供应链效率，为新零售助力。阿里在中间是一个平台角色，提供的是Bsbc中的service的功能。  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/e6d37ca4a87733f328399f3bc4bfe6d2.png "image.png")

在商品域，运营会操作一个“上架”动作，上架之后，商品就能在零售通上面对小店进行销售了。**是零售通业务非常关键的业务操作之一，因此涉及很多的数据校验和关联操作**。

针对上架，一个简化的业务流程如下所示：  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/dcd4646f4596dfcc9204005e13626893.png "image.png")

过程分解
----

像这么复杂的业务，我想应该没有人会写在一个service方法中吧。一个类解决不了，那就分治吧。

说实话，能想到分而治之的工程师，已经做的不错了，至少比没有分治思维要好很多。我也见过复杂程度相当的业务，连分解都没有，就是一堆方法和类的堆砌。

不过，这里存在一个问题：即很多同学过度的依赖工具或是辅助手段来实现分解。比如在我们的商品域中，类似的分解手段至少有3套以上，有自制的流程引擎，有依赖于数据库配置的流程处理：  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/f9cc8593e687fd83a2c57c917538c4e8.png "image.png")

本质上来讲，这些辅助手段做的都是一个pipeline的处理流程，没有其它。因此，我建议此处最好保持KISS（Keep It Simple and Stupid），即**最好是什么工具都不要用，次之是用一个极简的Pipeline模式，最差是使用像流程引擎这样的重方法**。

除非你的应用有极强的流程可视化和编排的诉求，否则我非常不推荐使用流程引擎等工具。第一，它会引入额外的复杂度，特别是那些需要持久化状态的流程引擎；第二，它会割裂代码，导致阅读代码的不顺畅。**大胆断言一下，全天下估计80%对流程引擎的使用都是得不偿失的**。

回到商品上架的问题，这里问题核心是工具吗？是设计模式带来的代码灵活性吗？显然不是，**问题的核心应该是如何分解问题和抽象问题**，知道金字塔原理的应该知道，此处，我们可以使用结构化分解将问题解构成一个有层级的金字塔结构：  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/94cc9920e1500bdf734ad51d8e38dfda.png "image.png")

按照这种分解写的代码，就像一本书，目录和内容清晰明了。

以商品上架为例，程序的入口是一个上架命令（OnSaleCommand）, 它由三个阶段（Phase）组成。

    @Command
    public class OnSaleNormalItemCmdExe {
    
        @Resource
        private OnSaleContextInitPhase onSaleContextInitPhase;
        @Resource
        private OnSaleDataCheckPhase onSaleDataCheckPhase;
        @Resource
        private OnSaleProcessPhase onSaleProcessPhase;
    
        @Override
        public Response execute(OnSaleNormalItemCmd cmd) {
            
            OnSaleContext onSaleContext = init(cmd);
            
            checkData(onSaleContext);
    
            process(onSaleContext);
    
            return Response.buildSuccess();
        }
    
        private OnSaleContext init(OnSaleNormalItemCmd cmd) {
            return onSaleContextInitPhase.init(cmd);
        }
    
        private void checkData(OnSaleContext onSaleContext) {
            onSaleDataCheckPhase.check(onSaleContext);
        }
    
        private void process(OnSaleContext onSaleContext) {
            onSaleProcessPhase.process(onSaleContext);
        }
    }

每个Phase又可以拆解成多个步骤（Step），以`OnSaleProcessPhase`为例，它是由一系列Step组成的：

    @Phase
    public class OnSaleProcessPhase {
    
        @Resource
        private PublishOfferStep publishOfferStep;
        @Resource
        private BackOfferBindStep backOfferBindStep;
        //省略其它step
    
        public void process(OnSaleContext onSaleContext){
            SupplierItem supplierItem = onSaleContext.getSupplierItem();
    
            // 生成OfferGroupNo
            generateOfferGroupNo(supplierItem);
           
           // 发布商品
            publishOffer(supplierItem);
    
            // 前后端库存绑定 backoffer域
            bindBackOfferStock(supplierItem);
    
            // 同步库存路由 backoffer域
            syncStockRoute(supplierItem);
    
            // 设置虚拟商品拓展字段
            setVirtualProductExtension(supplierItem);
    
            // 发货保障打标 offer域
            markSendProtection(supplierItem);
    
            // 记录变更内容ChangeDetail
            recordChangeDetail(supplierItem);
    
            // 同步供货价到BackOffer
            syncSupplyPriceToBackOffer(supplierItem);
    
            // 如果是组合商品打标，写扩展信息
            setCombineProductExtension(supplierItem);
    
            // 去售罄标
            removeSellOutTag(offerId);
    
            // 发送领域事件
            fireDomainEvent(supplierItem);
            
            // 关闭关联的待办事项
            closeIssues(supplierItem);
        }
    }

看到了吗，这就是商品上架这个复杂业务的业务流程。需要流程引擎吗？不需要，需要设计模式支撑吗？也不需要。对于这种业务流程的表达，简单朴素的组合方法模式（Composed Method）是再合适不过的了。

因此，在做过程分解的时候，我建议工程师不要把太多精力放在工具上，放在设计模式带来的灵活性上。而是应该多花时间在对问题分析，结构化分解，最后通过合理的抽象，形成合适的阶段（Phase）和步骤（Step）上。  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/ffdb2e5b4fca9492a9461b39e6ae8897.png "image.png")

过程分解后的两个问题
----------

的确，使用过程分解之后的代码，已经比以前的代码更清晰、更容易维护了。不过，还有两个问题值得我们去关注一下：

**1、领域知识被割裂肢解**

什么叫被肢解？因为我们到目前为止做的都是过程化拆解，导致没有一个聚合领域知识的地方。每个Use Case的代码只关心自己的处理流程，知识没有沉淀。

相同的业务逻辑会在多个Use Case中被重复实现，导致代码重复度高，即使有复用，最多也就是抽取一个util，代码对业务语义的表达能力很弱，从而影响代码的可读性和可理解性。

**2、代码的业务表达能力缺失**

试想下，在过程式的代码中，所做的事情无外乎就是取数据--做计算--存数据，在这种情况下，要如何通过代码显性化的表达我们的业务呢？ 说实话，很难做到，因为我们缺失了模型，以及模型之间的关系。脱离模型的业务表达，是缺少韵律和灵魂的。

举个例子，在上架过程中，有一个校验是检查库存的，其中对于组合品（CombineBackOffer）其库存的处理会和普通品不一样。原来的代码是这么写的：

    boolean isCombineProduct = supplierItem.getSign().isCombProductQuote();
    
    // supplier.usc warehouse needn't check
    if (WarehouseTypeEnum.isAliWarehouse(supplierItem.getWarehouseType())) {
    // quote warehosue check
    if (CollectionUtil.isEmpty(supplierItem.getWarehouseIdList()) && !isCombineProduct) {
        throw ExceptionFactory.makeFault(ServiceExceptionCode.SYSTEM_ERROR, "亲，不能发布Offer，请联系仓配运营人员，建立品仓关系！");
    }
    // inventory amount check
    Long sellableAmount = 0L;
    if (!isCombineProduct) {
        sellableAmount = normalBiz.acquireSellableAmount(supplierItem.getBackOfferId(), supplierItem.getWarehouseIdList());
    } else {
        //组套商品
        OfferModel backOffer = backOfferQueryService.getBackOffer(supplierItem.getBackOfferId());
        if (backOffer != null) {
            sellableAmount = backOffer.getOffer().getTradeModel().getTradeCondition().getAmountOnSale();
        }
    }
    if (sellableAmount < 1) {
        throw ExceptionFactory.makeFault(ServiceExceptionCode.SYSTEM_ERROR, "亲，实仓库存必须大于0才能发布，请确认已补货.\r[id:" + supplierItem.getId() + "]");
    }
    }

然而，如果我们在系统中引入领域模型之后，其代码会简化为如下：

    if(backOffer.isCloudWarehouse()){
        return;
    }
    
    if (backOffer.isNonInWarehouse()){
        throw new BizException("亲，不能发布Offer，请联系仓配运营人员，建立品仓关系！");
    }
    
    if (backOffer.getStockAmount() < 1){
        throw new BizException("亲，实仓库存必须大于0才能发布，请确认已补货.\r[id:" + backOffer.getSupplierItem().getCspuCode() + "]");
    }  

有没有发现，使用模型的表达要清晰易懂很多，而且也不需要做关于组合品的判断了，因为我们在系统中引入了更加贴近现实的对象模型（CombineBackOffer继承BackOffer），通过对象的多态可以消除我们代码中的大部分的if-else。  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/1a3747ff957ff032e447d07aded4c777.png "image.png")

过程分解+对象模型
---------

通过上面的案例，我们可以看到**有过程分解要好于没有分解**，**过程分解+对象模型要好于仅仅是过程分解**。对于商品上架这个case，如果采用过程分解+对象模型的方式，最终我们会得到一个如下的系统结构：  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/9eeedf8d588b933c7b336162490d1756.png "image.png")

写复杂业务的方法论
=========

通过上面案例的讲解，我想说，我已经交代了复杂业务代码要怎么写：**即自上而下的结构化分解+自下而上的面向对象分析**。

接下来，让我们把上面的案例进行进一步的提炼，形成一个可落地的方法论，从而可以泛化到更多的复杂业务场景。

上下结合
----

所谓上下结合，是指我们要**结合自上而下的过程分解和自下而上的对象建模**，螺旋式的构建我们的应用系统。这是一个动态的过程，两个步骤可以交替进行、也可以同时进行。

这两个步骤是相辅相成的，**上面的分析可以帮助我们更好的理清模型之间的关系，而下面的模型表达可以提升我们代码的复用度和业务语义表达能力**。

其过程如下图所示：  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/f1c493f72182e3ca5eb947278ae92ada.png "image.png")

使用这种上下结合的方式，我们就有可能在面对任何复杂的业务场景，都能写出干净整洁、易维护的代码。

能力下沉
----

一般来说实践DDD有两个过程：

**1\. 套概念阶段**

了解了一些DDD的概念，然后在代码中“使用”Aggregation Root，Bonded Context，Repository等等这些概念。更进一步，也会使用一定的分层策略。然而这种做法一般对复杂度的治理并没有多大作用。

**2\. 融会贯通阶段**

术语已经不再重要，理解DDD的本质是统一语言、边界划分和面向对象分析的方法。

大体上而言，我大概是在1.7的阶段，因为有一个问题一直在困扰我，就是哪些能力应该放在Domain层，是不是按照传统的做法，将所有的业务都收拢到Domain上，这样做合理吗？说实话，这个问题我一直没有想清楚。

因为在现实业务中，很多的功能都是用例特有的（Use case specific）的，如果“盲目”的使用Domain收拢业务并不见得能带来多大的益处。相反，这种收拢会导致Domain层的膨胀过厚，不够纯粹，反而会影响复用性和表达能力。

鉴于此，我最近的思考是我们应该采用**能力下沉**的策略。

所谓的能力下沉，是指我们不强求一次就能设计出Domain的能力，也不需要强制要求把所有的业务功能都放到Domain层，而是采用实用主义的态度，即只对那些需要在多个场景中需要被复用的能力进行抽象下沉，而不需要复用的，就暂时放在App层的Use Case里就好了。

注：Use Case是《架构整洁之道》里面的术语，简单理解就是响应一个Request的处理过程

通过实践，**我发现这种循序渐进的能力下沉策略，应该是一种更符合实际、更敏捷的方法。因为我们承认模型不是一次性设计出来的，而是迭代演化出来的。**

下沉的过程如下图所示，假设两个use case中，我们发现uc1的step3和uc2的step1有类似的功能，我们就可以考虑让其下沉到Domain层，从而增加代码的复用性。  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/3d16159d951560bd0006cfe71083e67b.png "image.png")

**指导下沉有两个关键指标：代码的复用性和内聚性**。

复用性是告诉我们When（什么时候该下沉了），即有重复代码的时候。内聚性是告诉我们How（要下沉到哪里），功能有没有内聚到恰当的实体上，有没有放到合适的层次上（因为Domain层的能力也是有两个层次的，一个是Domain Service这是相对比较粗的粒度，另一个是Domain的Model这个是最细粒度的复用）。

比如，在我们的商品域，经常需要判断一个商品是不是最小单位，是不是中包商品。像这种能力就非常有必要直接挂载在Model上。

    public class CSPU {
        private String code;
        private String baseCode;
        //省略其它属性
    
        /**
         * 单品是否为最小单位。
         *
         */
        public boolean isMinimumUnit(){
            return StringUtils.equals(code, baseCode);
        }
    
        /**
         * 针对中包的特殊处理
         *
         */
        public boolean isMidPackage(){
            return StringUtils.equals(code, midPackageCode);
        }
    }

之前，因为老系统中没有领域模型，没有CSPU这个实体。你会发现像判断单品是否为最小单位的逻辑是以`StringUtils.equals(code, baseCode)`的形式散落在代码的各个角落。这种代码的可理解性是可想而知的，至少我在第一眼看到这个代码的时候，是完全不知道什么意思。

业务技术要怎么做
========

写到这里，我想顺便回答一下很多业务技术同学的困惑，也是我之前的困惑：**即业务技术到底是在做业务，还是做技术？业务技术的技术性体现在哪里？**

通过上面的案例，我们可以看到业务所面临的复杂性并不亚于底层技术，要想写好业务代码也不是一件容易的事情。业务技术和底层技术人员唯一的区别是他们所面临的问题域不一样。

业务技术面对的问题域变化更多、面对的人更加庞杂。而底层技术面对的问题域更加稳定、但对技术的要求更加深。比如，如果你需要去开发Pandora，你就要对Classloader有更加深入的了解才行。

但是，不管是业务技术还是底层技术人员，有一些思维和能力都是共通的。比如，**分解问题的能力，抽象思维，结构化思维**等等。  
![image.png](https://ata2-img.cn-hangzhou.oss-pub.aliyun-inc.com/6e0c7910d80ba7d525ccc39fe02b42f2.png "image.png")

用我的话说就是：**“做不好业务开发的，也做不好技术底层开发，反之亦然。业务开发一点都不简单，只是我们很多人把它做“简单”了**

因此，如果从变化的角度来看，业务技术的难度一点不逊色于底层技术，其面临的挑战甚至更大。因此，我想对广大的从事业务技术开发的同学说：**沉下心来，夯实自己的基础技术能力、OO能力、建模能力... 不断提升抽象思维、结构化思维、思辨思维... 持续学习精进，写好代码。我们可以在业务技术岗做的很”技术“！**。

后记
==

这篇文章是我最近思考的一些总结，可能需要一些DDD和应用架构的知识做铺垫。否则的话，有些地方可能会显得有些唐突，或是没有那么有体感。

有时间的话，可以去看看《领域驱动设计》和《架构整洁之道》去了解一些前序知识。如果没有那么多时间，也可以快速浏览下我之前的文章[领域建模](https://yq.aliyun.com/articles/582084)去知晓一下我之前的思想脉络。

设计模式 供应链

**版权声明：**本文内容由阿里云实名注册用户自发贡献，版权归原作者所有，阿里云开发者社区不拥有其著作权，亦不承担相应法律责任。具体规则请查看《[阿里云开发者社区用户服务协议](https://developer.aliyun.com/article/768092)》和《[阿里云开发者社区知识产权保护指引](https://developer.aliyun.com/article/768093)》。如果您发现本社区中有涉嫌抄袭的内容，填写[侵权投诉表单](https://yida.alibaba-inc.com/o/right)进行举报，一经查实，本社区将立刻删除涉嫌侵权内容。

分享：

![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADwAAAA8CAIAAAC1nk4lAAABu0lEQVR42u2Z0aoDMQhE9/9/un0oXJbEOZpEAxfch1JCSCfuOI72+fzD52nQDbpBN+gG3aAbdAj0Yz1/6+898+bfyvuo9xd1cg5oc8UEN99KXQZOTgNt4pv3DIGHGMPJhaDd12LexNxwFbR6+ybdD8ORyWkzhEMSq821nFbqcf5ZpR6rl5nDrBKxvLiAuoGqgNiplWTQ8RzifHV1Jo3TwxeOosndOZyqEmWqh3noEDAzuiqccXHc12muhS5hlHVZivF+IppwgdCRWOSDdmEp4VMWDxifXFyYGMDylOQ7LS6RAgYozUPy1QM0wSx47htYNRtHOm3qlMKqLD9syKyI0HRAhXPTEWpkMj3cEKoeUZH4hk5zNWHSB4le1blwfx4hElvZZO+hSrRb+blCFSai663ZaSgnmM9pHsqA2eDCvs2NZU5HWhh1E5UbG7ZpjdPulXgu465XzT0izaI7Etnuw3O6cTYkERoUVkR3gshUdqcfVZx27TzbjIgbuT01dR0ss7mkG+f8U78aGYxszJzSQJsJB2p4kos5nDazyp2QwP8bheoBJtvtTU7Uuv+Sa9ANukE36AbdoBv0zecLqM3b9PUtqT8AAAAASUVORK5CYIIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==)

[](http://service.weibo.com/share/share.php?title=%E4%B8%80%E6%96%87%E6%95%99%E4%BC%9A%E4%BD%A0%E5%A6%82%E4%BD%95%E5%86%99%E5%A4%8D%E6%9D%82%E4%B8%9A%E5%8A%A1%E4%BB%A3%E7%A0%81%E4%BA%86%E8%A7%A3%E6%88%91%E7%9A%84%E4%BA%BA%E9%83%BD%E7%9F%A5%E9%81%93%EF%BC%8C%E6%88%91%E4%B8%80%E7%9B%B4%E5%9C%A8%E8%87%B4%E5%8A%9B%E4%BA%8E%E5%BA%94%E7%94%A8%E6%9E%B6%E6%9E%84%E5%92%8C%E4%BB%A3%E7%A0%81%E5%A4%8D%E6%9D%82%E5%BA%A6%E7%9A%84%E6%B2%BB%E7%90%86%E3%80%82%0D%0A%0D%0A%E8%BF%99%E4%B8%A4%E5%A4%A9%E5%9C%A8%E7%9C%8B%E9%9B%B6%E5%94%AE%E9%80%9A%E5%95%86%E5%93%81%E5%9F%9F%E7%9A%84%E4%BB%A3%E7%A0%81%E3%80%82%E9%9D%A2%E5%AF%B9%E9%9B%B6%E5%94%AE%E9%80%9A%E5%A6%82%E6%AD%A4%E5%A4%8D%E6%9D%82%E7%9A%84%E4%B8%9A%E5%8A%A1%E5%9C%BA%E6%99%AF%EF%BC%8C%E5%A6%82%E4%BD%95%E5%9C%A8%E6%9E%B6%E6%9E%84%E5%92%8C%E4%BB%A3%E7%A0%81%E5%B1%82%E9%9D%A2%E8%BF%9B%E8%A1%8C%E5%BA%94%E5%AF%B9%EF%BC%8C%E6%98%AF%E4%B8%80%E4%B8%AA%E6%96%B0%E8%AF%BE%E9%A2%98%E3%80%82%E9%92%88%E5%AF%B9%E8%AF%A5%E5%91%BD%E9%A2%98%EF%BC%8C%E6%88%91%E8%BF%9B%E8%A1%8C%E4%BA%86%E6%AF%94%E8%BE%83%E7%BB%86%E8%87%B4%E7%9A%84%E6%80%9D%E8%80%83%E5%92%8C%E7%A0%94%E7%A9%B6%E3%80%82&url=https%3A%2F%2Fdeveloper.aliyun.com%2Farticle%2F712581)

 [![](https://ucc.alicdn.com/pic/developer-ecology/f3cb3a49590542218c2a132c7f934393.png "人工智能")](/group/ai) 

[人工智能](/group/ai)

![](https://ucc.alicdn.com/pic/developer-ecology/53408f26933649ff809904e5aea257a2.png) 使用钉钉扫一扫加入圈子

\+ 订阅

了解行业+人工智能最先进的技术和实践，参与行业+人工智能实践项目

其他文章

*   [用尽每一寸GPU，阿里云cGPU容器技术白皮书重磅发布！](/article/771984)
*   [CSS样式更改——过渡、动画](/article/772192)
*   [如何搭建公司网站？](/article/772185)
*   [2020云栖大会开发者游乐园奖品大盘点（持续更新中）](/article/772184)
*   [一文解开java中字符串编码的小秘密](/article/772160)
*   [云栖大会，云效分论坛，9.18不见不散！](/article/772146)
*   [PostgreSQL 垃圾回收参数优化之 - maintenance\_work\_mem , autovacuum\_work\_mem](/article/772134)
*   [PostgreSQL 普通表在线转换为分区表 - online exchange to partition table](/article/772122)
*   [第一季收官之作！实时计算 Flink 极客训练营限额免费报名中](/article/772119)
*   [PostgreSQL pg\_rewind，时间线修复，脑裂修复，flashback - 从库开启读写后，回退为只读从库。异步主从发生角色切换后，主库rewind为新主库的从库](/article/772116)
*   [阿里云心选建站（个人或企业建站）](/article/772110)

展开 ![](https://img.alicdn.com/tfs/TB1m7Ihaf1H3KVjSZFHXXbKppXa-200-200.png)

let uc = new UccComment({ container: "#comment", bizCategory: 'yq-comment-type-article', objectId: GLOBAL\_CONFIG.articleId, subBizCategory: "yq-comment-reply-type-article", actionBizCategory: "yq-vote-comment", actionCode: "yq-vote-comment-like", subActionBizCategory: "yq-vote-sub-comment", subActionCode: "yq-vote-sub-comment-like", sourceAppCode: "developer-ecology", sourceBizCategory: "developer-ecology-group", subLimit: 5 }); uc.render();