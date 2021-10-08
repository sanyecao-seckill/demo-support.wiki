
## 数据库相关
### 库名：seckill
### SQL 建表语句：

```
CREATE TABLE `order_record` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `order_id` varchar(45) DEFAULT NULL COMMENT '订单编号',
  `product_id` varchar(45) DEFAULT NULL COMMENT '商品编号',
  `user_id` varchar(45) DEFAULT NULL COMMENT '用户ID',
  `buy_num` int(11) DEFAULT NULL COMMENT '购买数量',
  `order_price` decimal(11,2) DEFAULT NULL COMMENT '订单金额',
  `address` varchar(45) DEFAULT NULL COMMENT '下单地址',
  `pay_type` varchar(45) DEFAULT NULL COMMENT '支付方式',
  `order_time` datetime DEFAULT NULL COMMENT '下单时间',
  `order_status` int(11) DEFAULT NULL COMMENT '订单状态',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='订单表';


CREATE TABLE `product_info` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键id',
  `product_id` varchar(32) DEFAULT NULL COMMENT '商品编号',
  `product_name` varchar(45) DEFAULT NULL COMMENT '商品名称',
  `picture_url` varchar(128) DEFAULT NULL COMMENT '商品图片地址',
  `product_price` decimal(11,2) DEFAULT NULL COMMENT '商品价格',
  `create_time` datetime DEFAULT NULL COMMENT '创建时间',
  `creator` varchar(45) DEFAULT NULL COMMENT '创建人',
  `tag` int(11) DEFAULT '1' COMMENT '标识  1：正常商品，2：秒杀商品 3：预约商品',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='商品信息表';


CREATE TABLE `seckill_activity` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `activity_name` varchar(128) DEFAULT NULL COMMENT '活动名称',
  `product_id` varchar(32) DEFAULT NULL COMMENT '商品编号',
  `activity_start` datetime DEFAULT NULL COMMENT '活动开始时间',
  `activity_end` datetime DEFAULT NULL COMMENT '活动结束时间',
  `limit_num` int(11) DEFAULT NULL COMMENT '单次限购数量',
  `stock_num` int(11) DEFAULT NULL COMMENT '库存数量',
  `status` int(11) DEFAULT '0' COMMENT '活动状态\n0：未开始\n1：进行中\n2：已结束',
  `activity_picture_url` varchar(128) DEFAULT NULL COMMENT '活动商品图片',
  `activity_price` decimal(11,2) DEFAULT '0.00' COMMENT '活动价格',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='秒杀活动表';
```

### 商品表初始化一条数据SQL：
```
INSERT INTO `seckill`.`product_info` 
(`id`, `product_id`, `product_name`, `picture_url`, `product_price`, `create_time`, `creator`, `tag`) 
VALUES ('2', '20002002', '荣耀V40手机', '/images/product.jpg', '1298.00', '2021-08-18 00:00:00', 'system', '2');
```