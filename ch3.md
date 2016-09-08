<h1 style="text-align:center">檔案系統中跳轉</h1><br>
<p>我們需要學習的第一件事（除了打字之外）是如何在 Linux 檔案系統中跳轉。
在這一章節中，我們將介紹以下命令：</p>

<ul>
  <li>
    <p>pwd — 列印出當前工作目錄名</p>
  </li>
  <li>
    <p>cd — 更改目錄</p>
  </li>
  <li>
    <p>ls — 列出目錄內容</p>
  </li>
</ul>

<h3 id="section">理解檔案系統樹</h3>

<p>類似於 Windows，一個“類 Unix” 的作業系統，比如說 Linux，以分層目錄結構來組織所有檔。
這就意味著所有檔組成了一棵樹型目錄（有時候在其它系統中叫做資料夾），
這個目錄樹可能包含檔和其它的目錄。檔案系統中的第一級目錄稱為根目錄。
根目錄包含檔和子目錄，子目錄包含更多的檔和子目錄，依此類推。</p>

<p>注意(類 Unix 系統)不像 Windows ，每個存放裝置都有一個獨自的檔案系統。類 Unix 作業系統，
比如 Linux，總是只有一個單一的檔案系統樹，不管有多少個磁片或者存放裝置連接到電腦上。
根據負責維護系統安全的系統管理員的興致，存放裝置連接到（或著更精確些，是掛載到）目錄樹的各個節點上。</p>

<h3 id="section-1">當前工作目錄</h3>

<p class="figure"><img src="../images/3.png" alt="" /> <br />
圖1: 由圖形化檔案管理員顯示的檔案系統樹</p>

<p>大多數人都可能熟悉如圖1所示描述檔案系統樹的圖形檔案管理員。注意， 通常這是一棵
倒置的樹，也就是說，樹根在最上面，而各個枝幹在下面展開。</p>

<p>然而，命令列沒有圖片，所以我們需要考慮用不同的方法，在檔案系統樹中跳轉。</p>

<p>把檔案系統想像成一個迷宮形狀，就像一棵倒立的大樹，我們站在迷宮的中間位置。
在任意時刻，我們處於一個目錄裡面，我們能看到這個目錄包含的所有檔，
以及通往上面目錄（父目錄）的路徑，和下面的各個子目錄。我們所在的目錄則稱為
當前工作目錄。我們使用 pwd（print working directory(的縮寫)）命令，來顯示當前工作目錄。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ pwd
/home/me
</code></pre>
</div>

<p>當我們首次登錄系統（或者啟動終端模擬器會話）後，當前工作目錄是我們的家目錄。
每個使用者都有他自己的家目錄，當使用者以普通使用者的身份操控系統時，家目錄是唯一
允許用戶對檔進行寫入的地方。</p>

<h3 id="section-2">列出目錄內容</h3>

<p>列出一個目錄包含的檔及子目錄，使用 ls 命令。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ ls
Desktop Documents Music Pictures Public Templates Videos
</code></pre>
</div>

<p>實際上，用 ls 命令可以列出任一個目錄的內容，而不只是當前工作目錄的內容。
ls 命令還能完成許多有趣的事情。在下一章節，我們將介紹更多關於 ls 的知識。</p>

<h3 id="section-3">更改當前工作目錄</h3>

<p>要更改工作目錄（此刻，我們站在樹形迷宮裡面），我們用 cd 命令。輸入 cd,
然後輸入你想要去的工作目錄的路徑名。路徑名就是沿著目錄樹的分支
到達想要的目錄期間所經過的路線。路徑名可通過兩種方式來指定，一種是絕對路徑，
另一種是相對路徑。我們先來介紹絕對路徑。</p>

<h3 id="section-4">絕對路徑</h3>

<p>絕對路徑開始於根目錄，緊跟著目錄樹的一個個分支，一直到達所期望的目錄或檔。
例如，你的系統中有一個目錄，大多數系統程式都安裝在這個目錄下。這個目錄的
路徑名是 /usr/bin。它意味著從根目錄（用開頭的“/”表示）開始，有一個叫 “usr” 的
目錄包含了目錄 “bin”。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ cd /usr/bin
[me@linuxbox bin]$ pwd
/usr/bin
[me@linuxbox bin]$ ls
...Listing of many, many files ...
</code></pre>
</div>

<p>我們把工作目錄轉到 /usr/bin 目錄下，裡面裝滿了檔。注意 shell 提示符是怎樣改變的嗎？
為了方便，通常終端提示符自動顯示工作目錄名。</p>

<h3 id="section-5">相對路徑</h3>

<p>絕對路徑從根目錄開始，直到它的目的地，而相對路徑開始於工作目錄。
為了做到這個（用相對路徑表示）， 我們在檔案系統樹中用一對特殊符號來表示相對位置。
這對特殊符號是 “.” (點) 和 “..” (點點)。</p>

<p>符號 “.” 指的是工作目錄，”..” 指的是工作目錄的父目錄。下面的例子說明怎樣使用它。
讓我們再次把工作目錄切換到 /usr/bin：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ cd /usr/bin
[me@linuxbox bin]$ pwd
/usr/bin
</code></pre>
</div>

<p>好了，比方說我們想更改工作目錄到 /usr/bin 的父目錄 /usr。可以通過兩種方法來實現。可以使用絕對路徑名：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox bin]$ cd /usr
[me@linuxbox usr]$ pwd
/usr
</code></pre>
</div>

<p>或者， 也可以使用相對路徑：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox bin]$ cd ..
[me@linuxbox usr]$ pwd
/usr
</code></pre>
</div>

<p>兩種不同的方法，一樣的結果。我們應該選哪一個呢？ 選輸入量最少的那個！</p>

<p>同樣地，從目錄 /usr/ 到 /usr/bin 也有兩種途徑。可以使用絕對路徑：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox usr]$ cd /usr/bin
[me@linuxbox bin]$ pwd
/usr/bin
</code></pre>
</div>

<p>或者，也可以用相對路徑：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox usr]$ cd ./bin
[me@linuxbox bin]$ pwd
/usr/bin
</code></pre>
</div>

<p>有一件很重要的事，我必須指出來。在幾乎所有的情況下，你可以省略”./”。它是隱含地。輸入：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox usr]$ cd bin
</code></pre>
</div>

<p>實現相同的效果，如果不指定一個檔的目錄，那它的工作目錄會被假定為當前工作目錄。</p>

<h3 id="section-6">有用的快速鍵</h3>

<p>在表3-1中，列舉出了一些快速改變當前工作目錄的有效方法。</p>

<table class="multi">
<caption class="cap">表3-1: cd 快速鍵</caption>
<thead>
<tr>
<th class="title">快速鍵</th>
<th class="title">運行結果</th>
</tr>
</thead>
<tbody>
<tr>
<td>cd</td>
<td>更改工作目錄到你的家目錄。</td>
</tr>
<tr>
<td> cd -</td>
<td> 更改工作目錄到先前的工作目錄。</td>
</tr>
<tr>
<td id="tdlist">cd ~user_name</td>
<td> 更改工作目錄到使用者家目錄。例如, cd ~bob 會更改工作目錄到使用者“bob”的家目錄。</td>
</tr>
</tbody>
</table>

<blockquote>

  <p>關於檔案名的重要規則</p>

  <ol>
    <li>
      <p>以 “.” 字元開頭的檔案名是隱藏檔。這僅表示，ls 命令不能列出它們，
用 ls -a 命令就可以了。當你創建帳號後，幾個配置帳號的隱藏檔被放置在
你的家目錄下。稍後，我們會仔細研究一些隱藏檔，來定制你的系統環境。
另外，一些應用程式也會把它們的設定檔以隱藏檔的形式放在你的家目錄下面。</p>
    </li>
    <li>
      <p>檔案名和命令名是大小寫敏感的。檔案名 “File1” 和 “file1” 是指兩個不同的檔案名。</p>
    </li>
    <li>
      <p>Linux 沒有“檔副檔名”的概念，不像其它一些系統。可以用你喜歡的任何名字
來給文件起名。檔內容或用途由其它方法來決定。雖然類 Unix 的作業系統，
不用檔副檔名來決定檔的內容或用途，但是有些應用程式會。</p>
    </li>
    <li>
      <p>雖然 Linux 支持長檔名，檔案名可能包含空格，標點符號，但標點符號僅限
使用 “.”，“－”，底線。最重要的是，不要在檔案名中使用空格。如果你想表示詞與
詞間的空格，用底線來代替。過些時候，你會感激自己這樣做。</p>
    </li>
  </ol>
</blockquote>
