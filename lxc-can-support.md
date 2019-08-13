## やりたいこと
LXCでsocketcanを使いたい。lxcはsocket canのサポートがないので、追加したい。

## どうやってやる？
ゲスト-ホストやゲスト-ゲスト(いる？)の通信には、すでに存在するvxcanが有効。せっかくあるのだから使おう。  
仮想etherのサポートを拡張して、vxcanのサポートを追加する。ゲートウェイのサポートはそのあと考える。  


## lxcのネットワークサポートのmemo
AMD64でセルフビルドしたLXCをgdbで追うと、

	(gdb) bt
	#0  instantiate_veth (handler=0x55555575e900, netdev=0x55555575d170) at network.c:294
	#1  0x00007ffff7b8107d in lxc_create_network_priv (handler=0x55555575e900) at network.c:3259
	#2  lxc_create_network (handler=handler@entry=0x55555575e900) at network.c:4177
	#3  0x00007ffff7b89311 in lxc_spawn (handler=0x55555575e900) at start.c:1847
	#4  __lxc_start (name=name@entry=0x55555575a5e0 "centos", handler=handler@entry=0x55555575e900, ops=ops@entry=0x7ffff7dd4a40 <start_ops>, data=data@entry=0x7fffffffdb08, lxcpath=lxcpath@entry=0x55555575a5c0 "/usr/local/var/lib/lxc", daemonize=daemonize@entry=false, error_num=0x55555575a3d0) at start.c:2037
	#5  0x00007ffff7b898d7 in lxc_start (name=0x55555575a5e0 "centos", argv=argv@entry=0x7fffffffdbc0, handler=handler@entry=0x55555575e900, lxcpath=0x55555575a5c0 "/usr/local/var/lib/lxc", daemonize=<optimized out>, error_num=0x55555575a3d0) at start.c:2149
	#6  0x00007ffff7b718c3 in do_lxcapi_start (c=c@entry=0x55555575a390, useinit=useinit@entry=0, argv=0x7fffffffdbc0, argv@entry=0x0) at lxccontainer.c:1128
	#7  0x00007ffff7b71ff1 in lxcapi_start (c=0x55555575a390, useinit=0, argv=0x0) at lxccontainer.c:1162
	#8  0x000055555555592c in main (argc=<optimized out>, argv=<optimized out>) at tools/lxc_start.c:327

lxc_create_network_privにある、

		if (netdev_conf[netdev->type](handler, netdev)) {
			ERROR("Failed to create network device");
			return -1;
		}

が実処理への振り分け部分にようなので、ここでvxcan用の処理に分岐させる。
