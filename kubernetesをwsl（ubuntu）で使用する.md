# kubernetesをwsl（ubuntu）で使用する
 
1. docker for windows の設定画面でkubernetesタブの「Enabled kubernetes」にチェックを入れる
![image](https://user-images.githubusercontent.com/42575295/84587843-b0d28680-ae5d-11ea-826e-27aaf1e089df.png)

2. powershell で`cat C:\Users\[user名]\.kube\config`を確認すると設定が入っている
![image](https://user-images.githubusercontent.com/42575295/84588110-81247e00-ae5f-11ea-9814-f996641dcf55.png)

3. これをubuntu側のkubernetes設定ファイルにコピーする
```
$ cp /mnt/c/Users/[User名]/.kube/config ~/.kube
```

4. これでubunutu側でも同じコンテキストを使用できる
```
$ kubectl get ns --context=docker-desktop
NAME              STATUS   AGE
default           Active   18h
docker            Active   18h
kube-node-lease   Active   18h
kube-public       Active   18h
kube-system       Active   18h
manmaru           Active   17h
```