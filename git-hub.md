使用者 github 帳號 ex. s12345

使用者 github 帳號下的主網頁 ex. s12345.github.io (必須包括個人照片, 姓名, 學號與學經歷自我介紹資料)

使用者帳號下的課程作業倉儲 user-repo ex. s12345/2016fallcp_hw

使用者帳號下的課程作業倉儲 gh-pages 分支

使用者所屬組別的協同倉儲, group-repo ex. 各組組長下的組別倉儲 s12345/2016fallcp_ag1 (組員間採用 pull requests 進行協同)

使用者所屬組別的協同倉儲的分支 (各組資料內容呈現, 成員介紹引用各成員的主頁, 成員作業貢獻則引用各成員課程作業倉儲 gh-pages 頁面)

github 帳號 - 每一位修課成員都必須擁有一個 github 帳號, 原則上以 s學號 進行登錄, 若有例外, 則在各網頁批量處理後進行修改

github 帳號下的倉儲 - 根據成員所修課程, 各組員必須根據身份建立個人作業倉儲與各組倉儲 (若該成員為該組組員時)

課程命名: 2016fallcp

課程作業倉儲命名: 2016fallcp_hw

課程分組倉儲命名: 2016fallcp_ag1

github 帳號下的倉儲的分支 - 主要以 gh-pages 分支之網頁內容呈現為主

git 相關指令

git submodule 指令

git branch 指令

git checkout 指令

git add -A

git commit -m "提交訊息"

git clone 指令

git submodule update --init

git submodule add -b gh-pages repo-url local-path

git clone repo-url local-dir

cd local-dir

git submodule update --init