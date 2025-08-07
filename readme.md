# readme

这是部署工具的一个readme，有关的注意事项都写在了这里。

因为方便后续的工作进行以及开源，有关的服务准备写了一版docker启动的相关文件：其中包含的服务有：

elastic：elasticsearch、kibana

milvus：etcd、minio、milvus-standalone、attu

neo4j：



***在一切开始之前，请确保你已经开了共享文件，即docker可以对你的文件进行操作读写***

## elastic

elastic需要注意的是，这里依托了一些配置文件，因此启动前务必保证你的elastic的文件结构是如下的：
![1](./img/1.png)

在docker-compose的文件中写了有关的目录对应，可自行查看，如下：
![2](./img/2.png)

以及![3](./img/3.png)

这里已经预先在plugins中放置好了ik的插件，因此启动时就可以直接用IK分词器了。





***关于elastic，你需要做的有两件事！一件事是启动之前，一件事是启动之后：***

启动之前：

你需要查看kibana中的kibana.yml文件，将其中的elasticsearch.hosts改为你自己的ip

并且要将下面的elastic的密码改为你之后（第二步）想设置的密码。（这里我都是使用的elastic）。

账号不需要改。

启动之后：

需要进入elasticsearch的容器中![4](./img/4.png)

![5](./img/5.png)

在其容器中的exec中输入指令：

```sh
bin/elasticsearch-setup-passwords interactive
```

更改密码，应该是有5-6个用户需要更改密码，这里建议全部改成一样的，我改的全部都是elastic。

如此配置完成。点开kibana的容器（或者不点开只等待就可），界面中输出kibana is available即可进入5601端口了。即可使用。



## milvus

没什么要讲的好像。





## neo4j

在docker-compose文件中设置了账号的密码：neo4j/neo4j2025
可自行更改。



# 有关端口

对于端口的使用，这里列出如下：
elstic：

前端：5601。读写端口：9200

milvus：

前端（attu）：8000。读写端口：19530

neo4j：
前端：7474。读写端口：7687