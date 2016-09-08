<h1 style="text-align:center">探究作業系統</h1><br>
<p>既然我們已經知道了如何在檔案系統中跳轉，是時候開始 Linux 作業系統之旅了。然而在開始之前，我們先學習一些對研究
Linux 系統有説明的命令。</p>

<ul>
  <li>
    <p>ls — 列出目錄內容</p>
  </li>
  <li>
    <p>file — 確定檔案類型</p>
  </li>
  <li>
    <p>less — 流覽檔內容</p>
  </li>
</ul>

<h3 id="ls-">ls 樂趣</h3>

<p>有充分的理由證明，ls 可能是用戶最常使用的命令。通過它，我們可以知道目錄的內容，以及各種各樣重要檔和目錄的
屬性。正如我們所知道的，只要簡單的輸入 ls 就能看到在目前的目錄下所包含的檔和子目錄列表。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ ls
Desktop Documents Music Pictures Publica Templates Videos
</code></pre>
</div>

<p>除了當前工作目錄以外，也可以指定要列出內容的目錄，就像這樣：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>me@linuxbox ~]$ ls /usr
bin games   kerberos    libexec  sbin   src
etc include lib         local    share  tmp
</code></pre>
</div>

<p>甚至可以列出多個指定目錄的內容。在這個例子中，將會列出使用者家目錄（用字元“~”代表）和/usr 目錄的內容：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ ls ~ /usr
/home/me:
Desktop  Documents  Music  Pictures  Public  Templates  Videos

/usr:
bin  games      kerberos  libexec  sbin   src
etc  include    lib       local    share  tmp
</code></pre>
</div>

<p>我們也可以改變輸出格式，來得到更多的細節：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ ls -l
total 56
drwxrwxr-x 2  me  me  4096  2007-10-26  17:20  Desktop
drwxrwxr-x 2  me  me  4096  2007-10-26  17:20  Documents
drwxrwxr-x 2  me  me  4096  2007-10-26  17:20  Music
drwxrwxr-x 2  me  me  4096  2007-10-26  17:20  Pictures
drwxrwxr-x 2  me  me  4096  2007-10-26  17:20  Public
drwxrwxr-x 2  me  me  4096  2007-10-26  17:20  Templates
drwxrwxr-x 2  me  me  4096  2007-10-26  17:20  Videos
</code></pre>
</div>

<p>使用 ls 命令的“-l”選項，則結果以長模式輸出。</p>

<h3 id="section">選項和參數</h3>

<p>我們將學習一個非常重要的知識點，大多數命令是如何工作的。命令名經常會帶有一個或多個用來更正命令列為的選項，
更進一步，選項後面會帶有一個或多個參數，這些參數是命令作用的物件。所以大多數命令看起來像這樣：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>command -options arguments
</code></pre>
</div>

<p>大多數命令使用的選項，是由一個中劃線加上一個字元組成，例如，“-l”，但是許多命令，包括來自於
GNU 專案的命令，也支援長選項，長選項由兩個中劃線加上一個字組成。當然，
許多命令也允許把多個短選項串在一起使用。下面這個例子，ls 命令有兩個選項，
“l” 選項產生長格式輸出，“t”選項按檔修改時間的先後來排序。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ ls -lt
</code></pre>
</div>

<p>加上長選項 “–reverse”，則結果會以相反的順序輸出：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ ls -lt --reverse
</code></pre>
</div>

<p>ls 命令有大量的選項。表4-1列出了最常使用的選項。</p>

<table class="multi">
<caption class="cap">表 4-1: ls 命令選項 </caption>
<tr>
<th class="title" width="10%">選項</th>
<th width="20%">長選項</th>
<th>描述</th>
</tr>
<tr>
<td valign="top">-a</td>
<td>--all</td>
<td>列出所有檔，甚至包括檔案名以圓點開頭的默認會被隱藏的隱藏文件。</td>
</tr>
<tr>
<td valign="top">-d</td>
<td>--directory</td>
<td>通常，如果指定了目錄名，ls 命令會列出這個目錄中的內容，而不是目錄本身。
把這個選項與 -l 選項結合使用，可以看到所指定目錄的詳細資訊，而不是目錄中的內容。</td>
</tr>
<tr>
<td>-F</td>
<td>--classify</td>
<td>這個選項會在每個所列出的名字後面加上一個指示符。例如，如果名字是
目錄名，則會加上一個'/'字元。 </td>
</tr>
<tr>
<td>-h</td>
<td>--human-readable</td>
<td>當以長格式列出時，以人們可讀的格式，而不是以位元組數來顯示檔的大小。</td>
</tr>
<tr>
<td>-l</td>
<td> </td>
<td>以長格式顯示結果。 </td>
</tr>
<tr>
<td>-r</td>
<td>--reverse</td>
<td>以相反的順序來顯示結果。通常，ls 命令的輸出結果按照字母昇冪排列。</td>
</tr>
<tr>
<td>-S</td>
<td> </td>
<td>命令輸出結果按照檔大小來排序。 </td>
</tr>
<tr>
<td>-t</td>
<td> </td>
<td>按照修改時間來排序。</td>
</tr>
</table>

<h3 id="section-1">深入研究長格式輸出</h3>

<p>正如我們先前知道的，“-l”選項導致 ls 的輸出結果以長格式輸出。這種格式包含大量的有用資訊。下麵的例子目錄來自
於 Ubuntu 系統：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>-rw-r--r-- 1 root root 3576296 2007-04-03 11:05 Experience ubuntu.ogg
-rw-r--r-- 1 root root 1186219 2007-04-03 11:05 kubuntu-leaflet.png
-rw-r--r-- 1 root root   47584 2007-04-03 11:05 logo-Edubuntu.png
-rw-r--r-- 1 root root   44355 2007-04-03 11:05 logo-Kubuntu.png
-rw-r--r-- 1 root root   34391 2007-04-03 11:05 logo-Ubuntu.png
-rw-r--r-- 1 root root   32059 2007-04-03 11:05 oo-cd-cover.odf
-rw-r--r-- 1 root root  159744 2007-04-03 11:05 oo-derivatives.doc
-rw-r--r-- 1 root root   27837 2007-04-03 11:05 oo-maxwell.odt
-rw-r--r-- 1 root root   98816 2007-04-03 11:05 oo-trig.xls
-rw-r--r-- 1 root root  453764 2007-04-03 11:05 oo-welcome.odt
-rw-r--r-- 1 root root  358374 2007-04-03 11:05 ubuntu Sax.ogg
</code></pre>
</div>

<p>選一個檔，來看一下各個輸出欄位的含義：</p>

<table class="multi">
<caption class="cap">表 4-2: ls 長格式列表的欄位</caption>
<tr>
<th class="title">欄位</th>
<th class="title">含義</th>
</tr>
<tr>
<td valign="top" width="20%">-rw-r--r--</td>
<td valign="top">對於文件的存取權限。第一個字元指明檔案類型。在不同類型之間，
開頭的“－”說明是一個普通檔，“d”表明是一個目錄。其後三個字元是檔所有者的
存取權限，再其後的三個字元是檔所屬組中成員的存取權限，最後三個字元是其他所
有人的存取權限。這個欄位的完整含義將在第十章討論。 </td>
</tr>
<tr>
<td>1</td>
<td>檔的硬連結數目。參考隨後討論的關於連結的內容。 </td>
</tr>
<tr>
<td>root</td>
<td>文件屬主的用戶名。</td>
</tr>
<tr>
<td>root</td>
<td>檔所屬用戶組的名字。</td>
</tr>
<tr>
<td>32059</td>
<td>以位元組數表示的檔大小。</td>
</tr>
<tr>
<td>2007-04-03 11:05 </td>
<td>上次修改檔的時間和日期。</td>
</tr>
<tr>
<td>oo-cd-cover.odf </td>
<td>檔案名。</td>
</tr>
</table>

<h3 id="section-2">確定檔案類型</h3>

<p>隨著探究作業系統的進行，知道檔包含的內容是很有用的。我們將用 file 命令來確定檔的類型。我們之前討論過，
在 Linux 系統中，並不要求檔案名來反映檔的內容。然而，一個類似 “picture.jpg” 的檔案名，我們會期望它包含
JPEG 壓縮圖像，但 Linux 卻不這樣要求它。可以這樣調用 file 命令：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>file filename
</code></pre>
</div>

<p>當調用 file 命令後，file 命令會列印出檔內容的簡單描述。例如：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ file picture.jpg
picture.jpg: JPEG image data, JFIF standard 1.01
</code></pre>
</div>

<p>有許多種類型的文件。事實上，在類 Unix 作業系統中比如說 Linux 中，有個普遍的觀念就是“一切皆檔”。
隨著課程的進行，我們將會明白這句話是多麼的正確。</p>

<p>雖然系統中許多檔案格式是熟悉的，例如 MP3和 JPEG 文件，但也有一些檔案格式比較含蓄，極少數文件相當陌生。</p>

<h3 id="less-">用 less 流覽檔內容</h3>

<p>less 命令是一個用來流覽文字檔的程式。縱觀 Linux 系統，有許多人類可讀的文字檔。less 程式為我們檢查文字檔 提供了方便。</p>

<blockquote>

  <p>什麼是“文本”</p>

  <p>在電腦中，有許多方法可以表達資訊。所有的方法都涉及到，在資訊與一些數位之間確立一種關係，而這些數字可以
用來代表資訊。畢竟，電腦只能理解數位，這樣所有的資料都被轉換成數值來表示。</p>

  <p>有些數值表達法非常複雜（例如壓縮的視頻檔），而其它的就相當簡單。最早也是最簡單的一種表達法，叫做
ASCII 文本。ASCII（發音是”As-Key”）是美國資訊交換標準碼的簡稱。這是一個簡單的編碼方法，它首先
被用在電傳打字機上，用來實現鍵盤字元到數位的映射。</p>

  <p>文本是簡單的字元與數位之間的一對一映射。它非常緊湊。五十個字元的文本翻譯成五十個位元組的資料。文本只是包含
簡單的字元到數位的映射，理解這點很重要。它和一些文字處理器文檔不一樣，比如說由微軟和
OpenOffice.org 文檔 編輯器創建的檔。這些檔，和簡單的 ASCII
檔形成鮮明對比，它們包含許多非文本元素，來描述它的結構和格式。 普通的 ASCII
檔，只包含字元本身，和一些基本的控制符，像定位字元，回車符及分行符號。縱觀 Linux
系統，許多檔 以文本格式存儲，也有許多 Linux 工具來處理文字檔。甚至 Windows
也承認這種檔案格式的重要性。著名的 NOTEPAD.EXE 程式就是一個 ASCII
文字檔編輯器。</p>
</blockquote>

<p>為什麼我們要查看文字檔呢？ 因為許多包含系統設置的檔（叫做設定檔），是以文本格式存儲的，閱讀它們
可以更深入的瞭解系統是如何工作的。另外，許多系統所用到的實際程式（叫做腳本）也是以這種格式存儲的。
在隨後的章節裡，我們將要學習怎樣編輯文字檔，為的是修改系統設置，還要學習編寫自己的指令檔，但現在我們只是看看它們的內容而已。</p>

<p>less 命令是這樣使用的：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>less filename
</code></pre>
</div>

<p>一旦運行起來，less 程式允許你前後滾動檔。例如，要查看一個定義了系統中全部使用者身份的檔，輸入以下命令：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ less /etc/passwd
</code></pre>
</div>

<p>一旦 less 程式運行起來，我們就能流覽檔內容了。如果檔內容多於一頁，那麼我們可以上下滾動檔。按下“q”鍵，
退出 less 程式。</p>

<p>下表列出了 less 程式最常使用的鍵盤命令。</p>

<table class="multi">
<caption class="cap">表 4-3: less 命令</caption>
<tr>
<th class="title" width="30%">命令</th>
<th class="title">行為</th>
</tr>
<tr>
<td valign="top">Page UP or b</td>
<td valign="top">向上翻滾一頁</td>
</tr>
<tr>
<td valign="top">Page Down or space</td>
<td valign="top">向下翻滾一頁</td>
</tr>
<tr>
<td valign="top">UP Arrow</td>
<td valign="top">向上翻滾一行</td>
</tr>
<tr>
<td valign="top">Down Arrow</td>
<td valign="top">向下翻滾一行</td>
</tr>
<tr>
<td valign="top">G</td>
<td valign="top">移動到最後一行</td>
</tr>
<tr>
<td valign="top">1G or g</td>
<td valign="top">移動到開頭一行</td>
</tr>
<tr>
<td valign="top">/charaters</td>
<td valign="top">向前查找指定的字串</td>
</tr>
<tr>
<td valign="top">n</td>
<td valign="top">向前查找下一個出現的字串，這個字串是之前所指定查找的</td>
</tr>
<tr>
<td valign="top">h</td>
<td valign="top">顯示説明螢幕</td>
</tr>
<tr>
<td valign="top">q</td>
<td valign="top">退出 less 程式</td>
</tr>
</table>

<h3 id="less--more">less 就是 more（禪語：色即是空）</h3>

<p>less 程式是早期 Unix 程式 more 的改進版。“less” 這個名字，對習語 “less is more” 開了個玩笑，
這個習語是現代主義建築師和設計者的座右銘。</p>

<p>less 屬於”頁面調度器”程式類，這些程式允許通過頁方式，在一頁中輕鬆地流覽長長的文本文檔。然而 more
程式只能向前分頁流覽，而 less 程式允許前後分頁流覽，它還有很多其它的特性。</p>

<h3 id="section-3">旅行指南</h3>

<p>Linux 系統中，檔案系統佈局與類 Unix 系統的檔佈局很相似。實際上，一個已經發佈的標準，
叫做 Linux 檔案系統層次標準，詳細說明了這種設計模式。不是所有Linux發行版本都根據這個標準，但
大多數都是。</p>

<p>下一步，我們將在檔案系統中遊玩，來瞭解 Linux 系統的工作原理。這會給你一個溫習跳轉命令的機會。
我們會發現很多有趣的檔都是普通的可讀文本。將開始旅行，做做以下練習：</p>

<ol>
  <li>cd 到給定目錄</li>
  <li>列出目錄內容 ls -l</li>
  <li>如果看到一個有趣的檔，用 file 命令確定檔內容</li>
  <li>如果檔看起來像文本，試著用 less 命令流覽它</li>
</ol>

<hr />

<p>記得複製和粘貼技巧！如果你正在使用滑鼠，按兩下檔案名，來複製它，然後按下滑鼠中鍵，粘貼檔案名到命令列中。</p>

<hr />

<p>在系統中遊玩時，不要害怕粘花惹草。普通用戶是很難把東西弄亂的。那是系統管理員的工作！
如果一個命令抱怨一些事情，不要管它，儘管去玩別的東西。花一些時間四處走走。
系統是我們自己的，盡情地探究吧。記住在 Linux 中，沒有秘密存在！
表4-4僅僅列出了一些我們可以流覽的目錄。閒暇時試試看！</p>

<table class="multi">
<caption class="cap">表 4-4: Linux 系統中的目錄</caption>
<tr>
<th class="title">目錄</th>
<th class="title">評論</th>
</tr>
<tr>
<td valign="top">/</td>
<td valign="top">根目錄，萬物起源。</td>
</tr>
<tr>
<td valign="top">/bin</td>
<td valign="top">包含系統啟動和運行所必須的二進位程式。</td>
</tr>
<tr>
<td valign="top">/boot</td>
<td valign="top"><p>包含 Linux 內核，最初的 RMA 磁片映射（系統啟動時，由驅動程式所需），和
開機載入程式。</p>
<p>有趣的文件：</p>
<ul>
<li>/boot/grub/grub.conf or menu.lst， 被用來配置開機載入程式。</li>
<li>/boot/vmlinuz，Linux 內核。</li>
</ul>
</td>
</tr>
<tr>
<td valign="top">/dev</td>
<td valign="top">這是一個包含設備結點的特殊目錄。“一切都是檔”，也使用於設備。
在這個目錄裡，內核維護著它支援的設備。</td>
</tr>
<tr>
<td valign="top">/etc</td>
<td valign="top"><p>這個目錄包含所有系統層面的設定檔。它也包含一系列的 shell 腳本，
在系統啟動時，這些腳本會運行每個系統服務。這個目錄中的任何檔應該是可讀的文字檔。</p>
<p>有意思的文件：雖然/etc 目錄中的任何檔都有趣，但這裡只列出了一些我一直喜歡的文件：</p>
<ul>
<li>/etc/crontab， 定義自動運行的任務。</li>
<li>/etc/fstab，包含存放裝置的列表，以及與他們相關的掛載點。</li>
<li>/etc/passwd，包含用戶帳號列表。 </li>
</ul>
</td>
</tr>
<tr>
<td valign="top">/home</td>
<td valign="top">在通常的配置環境下，系統會在/home 下，給每個使用者分配一個目錄。普通只能
在他們自己的目錄下創建檔。這個限制保護系統免受錯誤的使用者活動破壞。</td>
</tr>
<tr>
<td valign="top">/lib </td>
<td valign="top">包含核心系統程式所需的庫檔。這些檔與 Windows 中的動態連結程式庫相似。</td>
</tr>
<tr>
<td valign="top">/lost+found </td>
<td valign="top">每個使用 Linux 檔案系統的格式化分區或設備，例如 ext3檔案系統，
都會有這個目錄。當部分恢復一個損壞的檔案系統時，會用到這個目錄。除非檔案系統
真正的損壞了，那麼這個目錄會是個空目錄。</td>
</tr>
<tr>
<td>/media </td>
<td>在現在的 Linux 系統中，/media 目錄會包含可移除媒體設備的掛載點，
例如 USB 驅動器，CD-ROMs 等等。這些設備連接到電腦之後，會自動地掛載到這個目錄結點下。
</td>
</tr>
<tr>
<td>/mnt</td>
<td>在早些的 Linux 系統中，/mnt 目錄包含可移除設備的掛載點。</td>
</tr>
<tr>
<td>/opt</td>
<td>這個/opt 目錄被用來安裝“可選的”軟體。這個主要用來存儲可能
安裝在系統中的商務軟體產品。</td>
</tr>
<tr>
<td>/proc</td>
<td>這個/proc 目錄很特殊。從存儲在硬碟上的檔的意義上說，它不是真正的檔案系統。
反而，它是一個由 Linux 內核維護的虛擬檔案系統。它所包含的檔是內核的窺視孔。這些檔是可讀的，
它們會告訴你內核是怎樣監管電腦的。</td>
</tr>
<tr>
<td>/root</td>
<td>root 帳戶的家目錄。</td>
</tr>
<tr>
<td>/sbin</td>
<td>這個目錄包含“系統”二進位檔案。它們是完成重大系統任務的程式，通常為超級使用者保留。</td>
</tr>
<tr>
<td>/tmp</td>
<td>這個/tmp 目錄，是用來存儲由各種程式創建的暫存檔案的地方。一些配置，導致系統每次
重新開機時，都會清空這個目錄。</td>
</tr>
<tr>
<td>/usr</td>
<td>在 Linux 系統中，/usr 目錄可能是最大的一個。它包含普通使用者所需要的所有程式和檔。</td>
</tr>
<tr>
<td>/usr/bin</td>
<td>/usr/bin 目錄包含系統安裝的可執行程式。通常，這個目錄會包含許多程式。</td>
</tr>
<tr>
<td>/usr/lib</td>
<td>包含由/usr/bin 目錄中的程式所用的共用庫。 </td>
</tr>
<tr>
<td>/usr/local</td>
<td>這個/usr/local 目錄，是非系統發行版本自帶，卻打算讓系統使用的程式的安裝目錄。
通常，由源碼編譯的程式會安裝在/usr/local/bin 目錄下。新安裝的 Linux 系統中，會存在這個目錄，
但卻是空目錄，直到系統管理員放些東西到它裡面。</td>
</tr>
<tr>
<td>/usr/sbin</td>
<td>包含許多系統管理程式。 </td>
</tr>
<tr>
<td>/usr/share</td>
<td>/usr/share 目錄包含許多由/usr/bin 目錄中的程式使用的共用資料。
其中包括像預設的設定檔，圖示，桌面背景，音訊檔等等。</td>
</tr>
<tr>
<td>/usr/share/doc</td>
<td>大多數安裝在系統中的套裝軟體會包含一些文檔。在/usr/share/doc 目錄下，
我們可以找到按照套裝軟體分類的文檔。</td>
</tr>
<tr>
<td>/var</td>
<td>除了/tmp 和/home 目錄之外，相對來說，目前我們看到的目錄是靜態的，這是說，
它們的內容不會改變。/var 目錄是可能需要改動的檔存儲的地方。各種資料庫，周邊同作檔，
用戶郵件等等，都駐紮在這裡。</td>
</tr>
<tr>
<td>/var/log</td>
<td>這個/var/log 目錄包含日誌檔，各種系統活動的記錄。這些文件非常重要，並且
應該時時監測它們。其中最重要的一個檔是/var/log/messages。注意，為了系統安全，在一些系統中，
你必須是超級使用者才能查看這些日誌檔。</td></tr>
</table>

<h3 id="section-4">符號連結</h3>

<p>在我們到處查看時，我們可能會看到一個目錄，列出像這樣的一條資訊：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>lrwxrwxrwx 1 root root 11 2007-08-11 07:34 libc.so.6 -&gt; libc-2.6.so
</code></pre>
</div>

<p>注意看，為何這條資訊第一個字元是“l”，並且有兩個檔案名呢？
這是一個特殊檔，叫做符號連結（也稱為軟連結或者 symlink ）。 在大多數“類 Unix” 系統中，
有可能一個檔被多個檔案名所指向。雖然這種特性的意義並不明顯，但它真地很有用。</p>

<p>描繪一下這樣的情景：一個程式要求使用某個包含在名為“foo”檔中的共用資源，但是“foo”經常改變版本號。
這樣，在檔案名中包含版本號，會是一個好主意，因此管理員或者其它相關方，會知道安裝了哪個“foo”版本。
這又會導致一個問題。如果我們更改了共用資源的名字，那麼我們必須跟蹤每個可能使用了
這個共用資源的程式，當每次這個資源的新版本被安裝後，都要讓使用了它的程式去尋找新的資源名。
這聽起來很沒趣。</p>

<p>這就是符號連結存在至今的原因。比方說，我們安裝了檔 “foo” 的 2.6 版本，它的
檔案名是 “foo-2.6”，然後創建了叫做 “foo” 的符號連結，這個符號連結指向 “foo-2.6”。
這意味著，當一個程式打開檔 “foo” 時，它實際上是打開文件 “foo-2.6”。
現在，每個人都很高興。依賴於 “foo” 檔的程式能找到這個檔，並且我們能知道安裝了哪個檔版本。
當升級到 “foo-2.7” 版本的時候，僅添加這個檔到檔案系統中，刪除符號連結 “foo”，
創建一個指向新版本的符號連結。這不僅解決了版本升級問題，而且還允許在系統中保存兩個不同的檔版本。
假想 “foo-2.7” 有個錯誤（該死的開發者！），那我們得回到原來的版本。
一樣的操作，我們只需要刪除指向新版本的符號連結，然後創建指向舊版本的符號連結就可以了。</p>

<p>在上面列出的目錄（來自於 Fedora 的 /lib 目錄）展示了一個叫做 “libc.so.6” 的符號連結，這個符號連結指向一個
叫做 “libc-2.6.so” 的共用庫檔。這意味著，尋找文件 “libc.so.6” 的程式，實際上得到是檔 “libc-2.6.so”。
在下一章節，我們將學習如何建立符號連結。</p>

<h3 id="section-5">硬連結</h3>

<p>討論到連結問題，我們需要提一下，還有一種連結類型，叫做硬連結。硬連結同樣允許檔有多個名字，
但是硬連結以不同的方法來創建多個檔案名。在下一章中，我們會談到更多符號連結與硬連結之間的差異問題。</p>

<h3 id="section-6">拓展閱讀</h3>

<ul>
  <li>
    <p>完整的 Linux 檔案系統層次體系標準可通過以下連結找到：</p>

    <p><a href="http://www.pathname.com/fhs/">http://www.pathname.com/fhs/</a></p>
  </li>
</ul>
