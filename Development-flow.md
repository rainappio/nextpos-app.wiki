[https://hackmd.io/XOOySmdvT5uqY9DocEK5Jw](https://hackmd.io/XOOySmdvT5uqY9DocEK5Jw)

# Development flow
## pull request:rebase and squash
* git push origin master  //推至自己的master上
* pull request，完成後應該會看到一串commit
* git log --oneline //查看commit紀錄
![](https://i.imgur.com/Mpm5u5k.png)
以上圖為例，rainapp本體上次merge在 1e50ebe (upstream/master) Merge pull request #99 from GGGODLIN/master
從72c2f87到dbb0aef都是上次merge之後開發的進度
目標：把超前upstream/master的commit合併成一個
* git rebase -i 1e50ebe 
* 出現vim，編輯內容：讓72c2f87維持pick，後面的換成s
* :wq保存並退出
* 再次跳出vim，讓使用者編輯commit訊息
* 留下1st commit message並編輯內容，其他的commit message刪掉
* git push -f origin master //強推到自己的master上
* 回去看剛剛的PR，會只剩下一個commit