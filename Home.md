# 簡単な使い方

## ファイル送信者側の操作 - その1
鍵を共有したい（起点）の人は以下のページに行きます。  
https://stage.dtgag2dwbg733.amplifyapp.com/?copy_url_pubkey  

ページに飛ぶと、クリップボードにアクセスしてもいいか聞かれるので「許可する」を押します。  
（「ブロック」を押した場合は、クリップボードにコピーする支援機能が動作しなくなります。）  

> ![image](https://github.com/segfo/x25519keyexchg-web/assets/1256242/e8211a85-ca91-4154-9007-db5bcaf715ae)
  
矢印のテキストボックスをクリックします。（送付用のURLがコピーされます）  
> ![image](https://github.com/segfo/x25519keyexchg-web/assets/1256242/01df529d-d4c2-4afc-968d-b9bb36adfc90)
  
コピーされたURLをファイル受信者にメール等で送ります。  
`https://stage.dtgag2dwbg733.amplifyapp.com?pubkey=6uAC8-C-rG2hwcjbpDWjN56uEiZGfnIQ7Py0oJ_vAxI`

## ファイル受信者の操作
受信したURLに飛ぶと以下のような画面が表示されるはずです。（都度秘密鍵が生成されるので、ブラウザによって共有されている鍵が異なります。）  
受信したURL：`https://stage.dtgag2dwbg733.amplifyapp.com?pubkey=6uAC8-C-rG2hwcjbpDWjN56uEiZGfnIQ7Py0oJ_vAxI`  

> ![image](https://github.com/segfo/x25519keyexchg-web/assets/1256242/16c7e130-5aec-4331-8a6e-d0ccbe6b6050)

矢印の部分クリックし、送付用の鍵（Rnf7k5...）を送り主にメール等で送ります。（送付用の鍵文字列をドラッグしてコピーしても問題ありません。）  
> ![image](https://github.com/segfo/x25519keyexchg-web/assets/1256242/acc52054-f30e-4cda-8b2c-ca4e861f52a8)

こちらはファイル開封用の共通鍵です。ファイルを受領・開封するまで保管してください。  
> ![image](https://github.com/segfo/x25519keyexchg-web/assets/1256242/d4628df1-2ac5-4275-906f-9103b647e182)

## ファイル送信者側の操作 - その2
ファイル受信者から受け取った鍵`Rnf7k5_mYmP0AuO34K1OeSGTkbr1CUXWQnwTSu_JUQU`を矢印の部分にペーストします。
> ![image](https://github.com/segfo/x25519keyexchg-web/assets/1256242/69ce83cc-12ed-4add-b31f-0f5158c17d95)

すると、共有鍵`_f6C5di5gMgbw1RLZG4Fbc_joLbqcKY11RaHnPJWY3o`が表示されるので、これを使ってZIPファイルなどを暗号化します。
> ![image](https://github.com/segfo/x25519keyexchg-web/assets/1256242/9ea237b1-7455-4011-95f8-14daf79be65d)

