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

デバイスの種類の追加は、network.hのこれを変えれば良いらしい。

	enum {
		LXC_NET_EMPTY,
		LXC_NET_VETH,
		LXC_NET_MACVLAN,
		LXC_NET_IPVLAN,
		LXC_NET_PHYS,
		LXC_NET_VLAN,
		LXC_NET_NONE,
		LXC_NET_VXCAN,
		LXC_NET_MAXCONFTYPE,
	};

これに連動して、network.cにあるこの2つのテーブルにもハンドラを追加する

	static  instantiate_cb netdev_conf[LXC_NET_MAXCONFTYPE + 1] = {
		[LXC_NET_VETH]    = instantiate_veth,
		[LXC_NET_MACVLAN] = instantiate_macvlan,
		[LXC_NET_IPVLAN]  = instantiate_ipvlan,
		[LXC_NET_VLAN]    = instantiate_vlan,
		[LXC_NET_PHYS]    = instantiate_phys,
		[LXC_NET_EMPTY]   = instantiate_empty,
		[LXC_NET_NONE]    = instantiate_none,
		[LXC_NET_VXCAN]   = instantiate_vxcan,
	};

	static  instantiate_cb netdev_deconf[LXC_NET_MAXCONFTYPE + 1] = {
		[LXC_NET_VETH]    = shutdown_veth,
		[LXC_NET_MACVLAN] = shutdown_macvlan,
		[LXC_NET_IPVLAN]  = shutdown_ipvlan,
		[LXC_NET_VLAN]    = shutdown_vlan,
		[LXC_NET_PHYS]    = shutdown_phys,
		[LXC_NET_EMPTY]   = shutdown_empty,
		[LXC_NET_NONE]    = shutdown_none,
		[LXC_NET_VXCAN]   = shutdown_vxcan,
	};

コンフィグファイルとの対応付けは、confile.cにそのまんまべた書きだった。

	static int set_config_net_type(const char *key, const char *value,
				       struct lxc_conf *lxc_conf, void *data)
	{
		struct lxc_netdev *netdev = data;
	
		if (lxc_config_value_empty(value))
			return clr_config_net_type(key, lxc_conf, data);
	
		if (!netdev)
			return -1;
	
		if (strcmp(value, "veth") == 0) {
			netdev->type = LXC_NET_VETH;
			lxc_list_init(&netdev->priv.veth_attr.ipv4_routes);
			lxc_list_init(&netdev->priv.veth_attr.ipv6_routes);
			lxc_veth_mode_to_flag(&netdev->priv.veth_attr.mode, "bridge");
		} else if (strcmp(value, "macvlan") == 0) {
			netdev->type = LXC_NET_MACVLAN;
			lxc_macvlan_mode_to_flag(&netdev->priv.macvlan_attr.mode, "private");
		} else if (strcmp(value, "ipvlan") == 0) {
			netdev->type = LXC_NET_IPVLAN;
			lxc_ipvlan_mode_to_flag(&netdev->priv.ipvlan_attr.mode, "l3");
			lxc_ipvlan_isolation_to_flag(&netdev->priv.ipvlan_attr.isolation, "bridge");
		} else if (strcmp(value, "vlan") == 0) {
			netdev->type = LXC_NET_VLAN;
		} else if (strcmp(value, "phys") == 0) {
			netdev->type = LXC_NET_PHYS;
		} else if (strcmp(value, "empty") == 0) {
			netdev->type = LXC_NET_EMPTY;
		} else if (strcmp(value, "none") == 0) {
			netdev->type = LXC_NET_NONE;
		} else if (strcmp(value, "vxcan") == 0) {
			netdev->type = LXC_NET_VXCAN;
		} else {
			ERROR("Invalid network type %s", value);
			return -1;
		}
	
		return 0;
	}

