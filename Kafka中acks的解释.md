# acks
acks参数，是在KafkaProducer中设置的，也就是生产者客户端里设置的。 

1. acks=0：意思就是我的KafkaProducer在客户端，只要把消息发送出去，不管那条数据有没有在哪怕Partition Leader上落到磁盘，我就不管他了，直接就认为这个消息发送成功了, 一定会丢失一些数据；
2. acks=1：意思只要Partition Leader接收到消息而且写入本地磁盘了，就认为成功了，不管他其他的Follower有没有同步过去这条消息了。
3. acks=all：Partition Leader接收到消息之后，还必须要求ISR列表里跟Leader保持同步的那些Follower都要把消息同步过去，才能认为这条消息是写入成功了。

**可以参考以下博文：** 

[Kafka中acks解释](https://blog.csdn.net/lbh199466/article/details/89951156)