# いろいろと起きたことと、解決メモ

## 特権コンテナの場合

Q. Yoctoで作ったrootfsをどうやってlxc上で動かすのか？

A. 'lxc-create -n _guest1_ -t none' で空コンテナを作成して(_guest1_ はコンテナの識別名)、'/var/lib/lxc/_guest1_/config'を[[適切に|write lxc config]]編集する。

Q. なんかrootfsのリマウントがかかるんですけど。。。

A. Yocto Imageをビルドしたときに入るマウント処理のせいっぽい。/etc/fstabから/dev/rootを/にマウントする記述の削除と、/etc/rcS.d/S06checkroot.shの実行を停止することで一応止まった。

Q. alsaをコンテナの中で使いたい

A. configに設定を追加することで見えるようになった  
    lxc.cgroup.devices.allow = c 116:* rwm  
    lxc.mount.entry = /dev/snd dev/snd none bind,optional,create=dir  


Q. canをどう取り扱うか？

A. socket canのnamespace対応が、4.14あたりから入っている。仮想イーサのような仮想デバイス(ブリッジ)はsocket canにのっていないが、cangwの機能を使うと、カーネル空間でcanデバイス間のルーティングをしてくれる。
   host/guestの役割によって構成は変わるが、can0→vcan0のルーティング設定をして、can0をhost、vcan0をguestに割り振ることでhost/guestでのcan共有ができそう。





