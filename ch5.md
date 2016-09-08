<h1 style="text-align:center">操作檔和目錄</h1><br>
<p>此時此刻，我們已經準備好了做些真正的工作！這一章節將會介紹以下命令：</p>

<ul>
  <li>
    <p>cp — 複製檔和目錄</p>
  </li>
  <li>
    <p>mv — 移動/重命名檔和目錄</p>
  </li>
  <li>
    <p>mkdir — 創建目錄</p>
  </li>
  <li>
    <p>rm — 刪除檔和目錄</p>
  </li>
  <li>
    <p>ln — 創建硬連結和符號連結</p>
  </li>
</ul>

<p>這五個命令屬於最常使用的 Linux 命令之列。它們用來操作檔和目錄。</p>

<p>現在，坦誠地說，用圖形檔案管理員來完成一些由這些命令執行的任務會更容易些。使用檔案管理員，
我們可以把檔從一個目錄拖放到另一個目錄，剪貼和粘貼檔，刪除檔等等。那麼，
為什麼還使用早期的命令列程式呢？</p>

<p>答案是命令列程式，功能強大靈活。雖然圖形檔案管理員能輕鬆地實現簡單的檔操作，但是對於
複雜的檔操作任務，則使用命令列程式比較容易完成。例如，怎樣複製一個目錄下的 HTML 檔
到另一個目錄，但這些 HTML 檔不存在於目標目錄，或者是檔版本新於目標目錄裡的檔？
要完成這個任務，使用檔案管理員相當難，使用命令列相當容易：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>cp -u *.html destination
</code></pre>
</div>

<h3 id="section">萬用字元</h3>

<p>在開始使用命令之前，我們需要介紹一個使命令列如此強大的 shell 特性。因為 shell 頻繁地使用
檔案名，shell 提供了特殊字元來説明你快速指定一組檔案名。這些特殊字元叫做萬用字元。
使用萬用字元（也以檔案名代換著稱）允許你依據字元類型來選擇檔案名。下表列出這些萬用字元
以及它們所選擇的物件：</p>

<table class="multi">
<caption class="cap">表5-1: 萬用字元</caption>
<tr>
<th class="title">萬用字元</th>
<th class="title">意義</th>
</tr>
<tr>
<td valign="top">*</td>
<td valign="top">匹配任意多個字元（包括零個或一個）</td>
</tr>
<tr>
<td valign="top">?</td>
<td valign="top">匹配任意一個字元（不包括零個）</td>
</tr>
<tr>
<td valign="top">[characters]</td>
<td valign="top">匹配任意一個屬於字元集中的字元</td>
</tr>
<tr>
<td valign="top">[!characters]</td>
<td valign="top">匹配任意一個不是字元集中的字元</td>
</tr>
<tr>
<td valign="top" width="25%">[ [:class:]]</td>
<td valign="top">匹配任意一個屬於指定字元類中的字元</td>
</tr>
</table>

<p>表5-2列出了最常使用的字元類：</p>

<table class="multi">
<caption class="cap">表5-2: 普遍使用的字元類</caption>
<tr>
<th class="title">字元類</th>
<th class="title">意義</th>
</tr>
<tr>
<td>[:alnum:]</td>
<td>匹配任意一個字母或數位</td>
</tr>
<tr>
<td>[:alpha:]</td>
<td>匹配任意一個字母</td>
</tr>
<tr>
<td>[:digit:]</td>
<td>匹配任意一個數字</td>
</tr>
<tr>
<td>[:lower:]</td>
<td>匹配任意一個小寫字母</td>
</tr>
<tr>
<td width="25%">[:upper]</td>
<td>匹配任意一個大寫字母</td>
</tr>
</table>

<p>借助萬用字元，為檔案名構建非常複雜的選擇標準成為可能。下面是一些類型匹配的範例:</p>

<table class="multi">
<caption class="cap">表5-3: 萬用字元範例</caption>
<tr>
<th class="title">模式</th>
<th class="title">匹配對象</th>
</tr>
<tr>
<td valign="top">*</td>
<td valign="top">所有檔</td>
</tr>
<tr>
<td valign="top">g*</td>
<td valign="top">檔案名以“g”開頭的檔</td>
</tr>
<tr>
<td valign="top">b*.txt</td>
<td valign="top">以"b"開頭，中間有零個或任意多個字元，並以".txt"結尾的文件</td>
</tr>
<tr>
<td valign="top">Data???</td>
<td valign="top">以“Data”開頭，其後緊接著3個字元的檔</td>
</tr>
<tr>
<td valign="top">[abc]*</td>
<td valign="top">檔案名以"a","b",或"c"開頭的文件</td>
</tr>
<tr>
<td valign="top">BACKUP.[0-9][0-9][0-9]</td>
<td valign="top">以"BACKUP."開頭，並緊接著3個數位的檔</td>
</tr>
<tr>
<td valign="top">[ [:upper:]]*</td>
<td valign="top">以大寫字母開頭的檔</td>
</tr>
<tr>
<td valign="top">[![:digit:]]*</td>
<td valign="top">不以數位開頭的檔</td>
</tr>
<tr>
<td valign="top" width="25%">*[[:lower:]123]</td>
<td valign="top">檔案名以小寫字母結尾，或以 “1”，“2”，或 “3” 結尾的文件</td>
</tr>
</table>

<p>接受檔名作為參數的任何命令，都可以使用萬用字元，我們會在第八章更深入的談到這個知識點。</p>

<blockquote>

  <p>字元範圍</p>

  <p>如果你用過別的類 Unix 系統的操作環境，或者是讀過這方面的書籍，你可能遇到過[A-Z]或
[a-z]形式的字元範圍標記法。這些都是傳統的 Unix 標記法，並且在早期的 Linux 版本中仍有效。
雖然它們仍然起作用，但是你必須小心地使用它們，因為它們不會產生你期望的輸出結果，除非
你合理地配置它們。從現在開始，你應該避免使用它們，並且用字元類來代替它們。</p>

  <p>萬用字元在 GUI 中也有效</p>

  <p>萬用字元非常重要，不僅因為它們經常用在命令列中，而且一些圖形檔案管理員也支援它們。</p>

  <ul>
    <li>
      <p>在 Nautilus (GNOME 檔案管理員）中，可以通過 Edit/Select 模式功能表項目來選擇檔。
輸入一個用萬用字元表示的檔選擇模式後，那麼當前所流覽的目錄中，所匹配的檔案名就會高亮顯示。</p>
    </li>
    <li>
      <p>在 Dolphin 和 Konqueror（KDE 檔案管理員）中，可以在位址欄中直接輸入萬用字元。例如，
如果你想查看目錄 /usr/bin 中，所有以小寫字母 ‘u’ 開頭的檔，
在地址欄中敲入 ‘/usr/bin/u*‘，則 檔案管理員會顯示匹配的結果。</p>
    </li>
  </ul>

  <p>最初源於命令列介面中的想法，在圖形介面中也適用。這就是使 Linux 桌面系統
如此強大的眾多原因中的一個</p>
</blockquote>

<h3 id="mkdir---">mkdir - 創建目錄</h3>

<p>mkdir 命令是用來創建目錄的。它這樣工作：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>mkdir directory...
</code></pre>
</div>

<p><strong>注意標記法:</strong> 在描述一個命令時（如上所示），當有三個圓點跟在一個命令的參數後面，
這意味著那個參數可以重複，就像這樣：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>mkdir dir1
</code></pre>
</div>

<p>會創建一個名為”dir1”的目錄，而</p>

<div class="highlighter-rouge"><pre class="highlight"><code>mkdir dir1 dir2 dir3
</code></pre>
</div>

<p>會創建三個目錄，名為 dir1, dir2, dir3。</p>

<h3 id="cp---">cp - 複製檔和目錄</h3>

<p>cp 命令，複製檔或者目錄。它有兩種使用方法：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>cp item1 item2
</code></pre>
</div>

<p>複製單個檔或目錄”item1”到檔或目錄”item2”，和：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>cp item... directory
</code></pre>
</div>

<p>複製多個專案（檔或目錄）到一個目錄下。</p>

<h3 id="section-1">有用的選項和實例</h3>

<p>這裡列舉了 cp 命令一些有用的選項（短選項和等效的長選項）：</p>

<table class="multi">
<caption class="cap">表5-4: cp 選項</caption>
<tr>
<th class="title">選項</th>
<th class="title">意義</th>
</tr>
<tr>
<td valign="top" width="25%">-a, --archive</td>
<td valign="top">複製檔和目錄，以及它們的屬性，包括所有權和許可權。
通常，複本具有使用者所操作檔的預設屬性。</td>
</tr>
<tr>
<td valign="top">-i, --interactive</td>
<td valign="top">在重寫已存在檔之前，提示用戶確認。如果這個選項不指定，
cp 命令會默認重寫文件。</td>
</tr>
<tr>
<td valign="top">-r, --recursive</td>
<td valign="top">遞迴地複製目錄及目錄中的內容。當複製目錄時，
需要這個選項（或者-a 選項）。</td>
</tr>
<tr>
<td valign="top">-u, --update </td>
<td valign="top">當把檔從一個目錄複寫到另一個目錄時，僅複製
目標目錄中不存在的檔，或者是檔內容新於目標目錄中已經存在的檔。</td>
</tr>
<tr>
<td valign="top">-v, --verbose</td>
<td valign="top">顯示翔實的命令操作資訊</td>
</tr>
</table>

<table class="multi">
<caption class="cap">表5-5: cp 實例</caption>
<tr>
<th class="title">命令</th>
<th class="title">運行結果</th>
</tr>
<tr>
<td valign="top" width="25%">cp file1 file2</td>
<td valign="top">複製檔 file1 內容到檔 file2。如果 file2 已經存在，
file2 的內容會被 file1 的內容重寫。如果 file2 不存在，則會創建 file2。</td>
</tr>
<tr>
<td valign="top">cp -i file1 file2 </td>
<td valign="top">這條命令和上面的命令一樣，除了如果文件 file2 存在的話，在檔 file2 被重寫之前，
會提示使用者確認資訊。</td>
</tr>
<tr>
<td valign="top">cp file1 file2 dir1 </td>
<td valign="top">複製檔 file1 和檔 file2 到目錄 dir1。目錄 dir1 必須存在。
</td>
</tr>
<tr>
<td valign="top">cp dir1/* dir2 </td>
<td valign="top">使用一個萬用字元，在目錄 dir1 中的所有檔都被複製到目錄 dir2 中。
dir2 必須已經存在。</td>
</tr>
<tr>
<td valign="top">cp -r dir1 dir2 </td>
<td valign="top">複製目錄 dir1 中的內容到目錄 dir2。如果目錄 dir2 不存在，
創建目錄 dir2，操作完成後，目錄 dir2 中的內容和 dir1 中的一樣。
如果目錄 dir2 存在，則目錄 dir1 (和目錄中的內容)將會被複製到 dir2 中。</td>
</tr>
</table>

<h3 id="mv---">mv - 移動和重命名檔</h3>

<p>mv 命令可以執行檔移動和檔命名任務，這依賴於你怎樣使用它。任何一種
情況下，完成操作之後，原來的檔案名不再存在。mv 使用方法與 cp 很相像：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>mv item1 item2
</code></pre>
</div>

<p>把檔或目錄 “item1” 移動或重命名為 “item2”, 或者：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>mv item... directory
</code></pre>
</div>

<p>把一個或多個條目從一個目錄移動到另一個目錄中。</p>

<h3 id="section-2">有用的選項和實例</h3>

<p>mv 與 cp 共用了很多一樣的選項：</p>

<table class="multi">
<caption class="cap">表5-6: mv 選項</caption>
<tr>
<th class="title">選項</th>
<th class="title">意義</th>
</tr>
<tr>
<td valign="top" width="25%">-i --interactive</td>
<td valign="top">在重寫一個已經存在的檔之前，提示使用者確認資訊。
<b>如果不指定這個選項，mv 命令會預設重寫檔內容。</b></td>
</tr>
<tr>
<td valign="top">-u --update</td>
<td valign="top">當把檔從一個目錄移動另一個目錄時，只是移動不存在的檔，
或者檔內容新於目標目錄相對應檔的內容。</td>
</tr>
<tr>
<td valign="top">-v --verbose</td>
<td valign="top">當操作 mv 命令時，顯示翔實的操作資訊。</td>
</tr>
</table>

<table class="multi">
<caption class="cap">表5-7: mv 實例</caption>
<tr>
<td class="title">mv file1 file2</td>
<td class="title">移動 file1 到 file2。<b>如果 file2 存在，它的內容會被 file1 的內容重寫。
</b>如果 file2 不存在，則創建 file2。<b> 每種情況下，file1 不再存在。</b></td>
</tr>
<tr>
<td valign="top" width="25%">mv -i file1 file2</td>
<td valign="top">除了如果 file2 存在的話，在 file2 被重寫之前，用戶會得到
提示資訊外，這個和上面的選項一樣。</td>
</tr>
<tr>
<td valign="top">mv file1 file2 dir1</td>
<td valign="top">移動 file1 和 file2 到目錄 dir1 中。dir1 必須已經存在。</td>
</tr>
<tr>
<td valign="top">mv dir1 dir2</td>
<td valign="top">如果目錄 dir2 不存在，創建目錄 dir2，並且移動目錄 dir1 的內容到
目錄 dir2 中，同時刪除目錄 dir1。如果目錄 dir2 存在，移動目錄 dir1（及它的內容）到目錄 dir2。</td>
</tr>
</table>

<h3 id="rm---">rm - 刪除檔和目錄</h3>

<p>rm 命令用來移除（刪除）檔和目錄：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>rm item...
</code></pre>
</div>

<p>“item”代表一個或多個檔或目錄。</p>

<h3 id="section-3">有用的選項和實例</h3>

<p>下表是一些普遍使用的 rm 選項：</p>

<table class="multi">
<caption class="cap">表5-8: rm 選項</caption>
<tr>
<th class="title">選項</th>
<th class="title">意義</th>
</tr>
<tr>
<td valign="top" width="25%">-i, --interactive </td>
<td valign="top">在刪除已存在的檔前，提示使用者確認資訊。
<b>如果不指定這個選項，rm 會默默地刪除檔</b>
</td>
</tr>
<tr>
<td valign="top">-r, --recursive</td>
<td valign="top">遞迴地刪除檔，這意味著，如果要刪除一個目錄，而此目錄
又包含子目錄，那麼子目錄也會被刪除。要刪除一個目錄，必須指定這個選項。</td>
</tr>
<tr>
<td valign="top">-f, --force</td>
<td valign="top">忽視不存在的檔，不顯示提示資訊。這選項顛覆了“--interactive”選項。</td>
</tr>
<tr>
<td valign="top">-v, --verbose</td>
<td valign="top">在執行 rm 命令時，顯示翔實的操作資訊。</td>
</tr>
</table>

<table class="multi">
<caption class="cap">表5-9: rm 實例</caption>
<tr>
<th class="title">命令</th>
<th class="title">運行結果</th>
</tr>
<tr>
<td valign="top" width="25%">rm file1</td>
<td valign="top">默默地刪除檔</td>
</tr>
<tr>
<td valign="top">rm -i file1</td>
<td valign="top">除了在刪除檔之前，提示使用者確認資訊之外，和上面的命令作用一樣。</td>
</tr>
<tr>
<td valign="top">rm -r file1 dir1</td>
<td valign="top">刪除檔 file1, 目錄 dir1，及 dir1 中的內容。</td>
</tr>
<tr>
<td valign="top">rm -rf file1 dir1</td>
<td valign="top">同上，除了如果檔 file1，或目錄 dir1 不存在的話，rm 仍會繼續執行。</td>
</tr>
</table>

<blockquote>

  <p>小心 rm!</p>

  <p>類 Unix 的作業系統，比如說 Linux，沒有復原命令。一旦你用 rm 刪除了一些東西，
它就消失了。Linux 假定你很聰明，你知道你在做什麼。</p>

  <p>尤其要小心萬用字元。思考一下這個經典的例子。假如說，你只想刪除一個目錄中的 HTML
文件。輸入：</p>

  <p><em>rm *.html</em></p>

  <p>這是正確的，如果你不小心在 “*” 和 “.html” 之間多輸入了一個空格，就像這樣：</p>

  <p><em>rm * .html</em></p>

  <p>這個 rm 命令會刪除目錄中的所有檔，還會抱怨沒有檔叫做 “.html”。</p>

  <p><em>小貼士。</em> 無論什麼時候，rm 命令用到萬用字元（除了仔細檢查輸入的內容外！），
用 ls 命令來測試萬用字元。這會讓你看到要刪除的檔列表。然後按下上箭頭按鍵，重新調用
剛剛執行的命令，用 rm 替換 ls。</p>
</blockquote>

<h3 id="ln--">ln — 創建連結</h3>

<p>ln 命令即可創建硬連結，也可以創建符號連結。可以用其中一種方法來使用它：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>ln file link
</code></pre>
</div>

<p>創建硬連結，和：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>ln -s item link
</code></pre>
</div>

<p>創建符號連結，”item” 可以是一個檔或是一個目錄。</p>

<h3 id="section-4">硬連結</h3>

<p>硬連結和符號連結比起來，硬連結是最初 Unix 創建連結的方式，而符號連結更加現代。
在預設情況下，每個檔有一個硬連結，這個硬連結給檔起名字。當我們創建一個
硬連結以後，就為檔創建了一個額外的目錄條目。硬連結有兩個重要局限性：</p>

<ol>
  <li>
    <p>一個硬連結不能關聯它所在檔案系統之外的檔。這是說一個連結不能關聯
與連結本身不在同一個磁碟分割上的檔。</p>
  </li>
  <li>
    <p>一個硬連結不能關聯一個目錄。</p>
  </li>
</ol>

<p>一個硬連結和檔本身沒有什麼區別。不像符號連結，當你列出一個包含硬連結的目錄
內容時，你會看到沒有特殊的連結指示說明。當一個硬連結被刪除時，這個連結
被刪除，但是檔本身的內容仍然存在（這是說，它所占的磁碟空間不會被重新分配），
直到所有關聯這個檔的連結都刪除掉。知道硬連結很重要，因為你可能有時
會遇到它們，但現在實際中更喜歡使用符號連結，下一步我們會討論符號連結。</p>

<h3 id="section-5">符號連結</h3>

<p>創建符號連結是為了克服硬連結的局限性。符號連結生效，是通過創建一個
特殊類型的檔，這個檔包含一個關聯檔或目錄的文本指標。在這一方面，
它們和 Windows 的快捷方式差不多，當然，符號連結早於 Windows 的快捷方式
很多年;-)</p>

<p>一個符號連結指向一個檔，而且這個符號連結本身與其它的符號連結幾乎沒有區別。
例如，如果你往一個符號連結裡面寫入東西，那麼相關聯的檔也被寫入。然而，
當你刪除一個符號連結時，只有這個連結被刪除，而不是檔自身。如果先於符號連結
刪除檔，這個連結仍然存在，但是不指向任何東西。在這種情況下，這個連結被稱為
壞連結。在許多實現中，ls 命令會以不同的顏色展示壞連結，比如說紅色，來顯示它們
的存在。</p>

<p>關於連結的概念，看起來很迷惑，但不要膽怯。我們將要試著練習
這些命令，希望，它變得清晰起來。</p>

<h3 id="section-6">創建遊戲場（實戰演習）</h3>

<p>下面我們將要做些真正的檔操作，讓我們先建立一個安全地帶，
來玩一下文件操作命令。首先，我們需要一個工作目錄。在我們的
家目錄下創建一個叫做“playground”的目錄。</p>

<h3 id="section-7">創建目錄</h3>

<p>mkdir 命令被用來創建目錄。首先確定我們在我們的家目錄下，來創建 playground 目錄，
然後創建這個新目錄：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ cd
[me@linuxbox ~]$ mkdir playground
</code></pre>
</div>

<p>為了讓我們的遊戲場更加有趣，在 playground 目錄下創建一對目錄
，分別叫做 “dir1” 和 “dir2”。更改我們的當前工作目錄到 playground，然後
執行 mkdir 命令：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ cd playground
[me@linuxbox playground]$ mkdir dir1 dir2
</code></pre>
</div>

<p>注意到 mkdir 命令可以接受多個參數，它允許我們用一個命令來創建這兩個目錄。</p>

<p>###　複製檔</p>

<p>下一步，讓我們得到一些資料到我們的遊戲場中。通過複製一個檔來實現目的。
使用 cp 命令，我們從 /etc 目錄複寫 passwd 檔到當前工作目錄下：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ cp /etc/passwd .
</code></pre>
</div>

<p>注意：我們怎樣使用當前工作目錄的快捷方式，命令末尾的單個圓點。如果我們執行 ls 命令，
可以看到我們的檔：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ ls -l
total 12
drwxrwxr-x 2  me  me   4096 2008-01-10 16:40 dir1
drwxrwxr-x 2  me  me   4096 2008-01-10 16:40 dir2
-rw-r--r-- 1  me  me   1650 2008-01-10 16:07 passwd
</code></pre>
</div>

<p>現在，僅僅是為了高興，重複操作複製命令，使用”-v”選項（嘮叨），看一個它的作用：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ cp -v /etc/passwd .
`/etc/passwd' -&gt; `./passwd'
</code></pre>
</div>

<p>cp 命令再一次執行了複製操作，但是這次顯示了一條簡潔的資訊，指明它
進行了什麼操作。注意，cp 沒有警告，就重寫了第一次複製的檔。這是一個案例，
cp 假定你知道你的所作所為。為了得到警示資訊，在命令中包含”-i”選項：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ cp -i /etc/passwd .
cp: overwrite `./passwd'?
</code></pre>
</div>

<p>回應命令提示資訊，輸入”y”，文件就會被重寫，其它的字元（例如，”n”）會導致 cp 命令不理會文件。</p>

<h3 id="section-8">移動和重命名檔</h3>

<p>現在，”passwd” 這個名字，看起來不怎麼有趣，這是個遊戲場，所以我們給它改個名字：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ mv passwd fun
</code></pre>
</div>

<p>讓我們來傳送 fun 檔，通過移動重命名的檔到各個子目錄，
然後再把它移回到目前的目錄：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ mv fun dir1
</code></pre>
</div>

<p>首先，把 fun 檔移動目錄 dir1 中，然後：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ mv dir1/fun dir2
</code></pre>
</div>

<p>再把 fun 檔從 dir1 移到目錄 dir2, 然後：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ mv dir2/fun .
</code></pre>
</div>

<p>最後，再把 fun 檔帶回到當前工作目錄。下一步，來看看移動目錄的效果。
首先，我們先移動我們的資料檔案到 dir1 目錄：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ mv fun dir1
</code></pre>
</div>

<p>然後移動 dir1到 dir2目錄，用 ls 來確認執行結果:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ mv dir1 dir2
[me@linuxbox playground]$ ls -l dir2
total 4
drwxrwxr-x 2 me me 4096 2008-01-11 06:06 dir1
[me@linuxbox playground]$ ls -l dir2/dir1
total 4
-rw-r--r-- 1 me me 1650 2008-01-10 16:33 fun
</code></pre>
</div>

<p>注意：因為目錄 dir2 已經存在，mv 命令移動 dir1 到 dir2 目錄。如果 dir2 不存在，
mv 會重新命名 dir1 為 dir2。最後，把所有的東西放回原處。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ mv dir2/dir1 .
[me@linuxbox playground]$ mv dir1/fun .
</code></pre>
</div>

<h3 id="section-9">創建硬連結</h3>

<p>現在，我們試著創建連結。首先是硬連結。我們創建一些關聯我們
資料檔案的連結：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ ln fun fun-hard
[me@linuxbox playground]$ ln fun dir1/fun-hard
[me@linuxbox playground]$ ln fun dir2/fun-hard
</code></pre>
</div>

<p>所以現在，我們有四個檔”fun”的實例。看一下目錄 playground 中的內容：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ ls -l
total 16
drwxrwxr-x 2 me  me 4096 2008-01-14 16:17 dir1
drwxrwxr-x 2 me  me 4096 2008-01-14 16:17 dir2
-rw-r--r-- 4 me  me 1650 2008-01-10 16:33 fun
-rw-r--r-- 4 me  me 1650 2008-01-10 16:33 fun-hard
</code></pre>
</div>

<p>注意到一件事，列表中，檔 fun 和 fun-hard 的第二個欄位是”4”，這個數字
是檔”fun”的硬連結數目。你要記得一個檔至少有一個硬連結，因為檔
名就是由連結創建的。所以，我們怎樣知道實際上 fun 和 fun-hard 是一樣的檔呢？
在這個例子裡，ls 不是很有用。雖然我們能夠看到 fun 和 fun-hard 檔大小一樣
（第五欄位），但我們的清單沒有提供可靠的資訊來確定（這兩個檔一樣）。
為了解決這個問題，我們更深入的研究一下。</p>

<p>當考慮到硬連結的時候，我們可以假設檔由兩部分組成：包含檔內容的資料部分和持有檔案名的名字部分
，這將有助於我們理解這個概念。當我們創建檔硬連結的時候，實際上是為檔創建了額外的名字部分，
並且這些名字都關係到相同的資料部分。這時系統會分配一連串的磁片給所謂的索引節點，然後索引節點與文
件名字部分相關聯。因此每一個硬連結都關係到一個具體的包含檔內容的索引節點。</p>

<p>ls 命令有一種方法，來展示（檔索引節點）的資訊。在命令中加上”-i”選項：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ ls -li
total 16
12353539 drwxrwxr-x 2 me  me 4096  2008-01-14  16:17  dir1
12353540 drwxrwxr-x 2 me  me 4096  2008-01-14  16:17  dir2
12353538 -rw-r--r-- 4 me  me 1650  2008-01-10  16:33  fun
12353538 -rw-r--r-- 4 me  me 1650  2008-01-10  16:33  fun-hard
</code></pre>
</div>

<p>在這個版本的列表中，第一欄位表示檔索引節點號，正如我們所見到的，
fun 和 fun-hard 共用一樣的索引節點號，這就證實這兩個檔是一樣的檔。</p>

<h3 id="section-10">創建符號連結</h3>

<p>建立符號連結的目的是為了克服硬連結的兩個缺點：硬連結不能跨越物理設備，
硬連結不能關聯目錄，只能是檔。符號連結是檔的特殊類型，它包含一個指向
目的檔案或目錄的文本指標。</p>

<p>符號連結的建立過程相似於創建硬連結：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ ln -s fun fun-sym
[me@linuxbox playground]$ ln -s ../fun dir1/fun-sym
[me@linuxbox playground]$ ln -s ../fun dir2/fun-sym
</code></pre>
</div>

<p>第一個實例相當直接，在 ln 命令中，簡單地加上”-s”選項就可以創建一個符號連結，
而不是一個硬連結。下面兩個例子又是怎樣呢？ 記住，當我們創建一個符號連結
的時候，會建立一個目的檔案在哪裡和符號連結有關聯的文本描述。如果我們看看
ls 命令的輸出結果，比較容易理解。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ ls -l dir1
total 4
-rw-r--r-- 4 me  me 1650 2008-01-10 16:33 fun-hard
lrwxrwxrwx 1 me  me    6 2008-01-15 15:17 fun-sym -&gt; ../fun
</code></pre>
</div>

<p>目錄 dir1 中，fun-sym 的列表說明了它是一個符號連結，通過在第一欄位中的首字元”l”
可知，並且它還指向”../fun”，也是正確的。相對於 fun-sym 的存儲位置，fun 在它的
上一個目錄。同時注意，符號連結檔的長度是6，這是字串”../fun”所包含的字元數，
而不是符號連結所指向的檔長度。</p>

<p>當建立符號連結時，你即可以使用絕對路徑名：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>ln -s /home/me/playground/fun dir1/fun-sym
</code></pre>
</div>

<p>也可用相對路徑名，正如前面例題所展示的。使用相對路徑名更令人滿意，
因為它允許一個包含符號連結的目錄重命名或移動，而不會破壞連結。</p>

<p>除了普通檔，符號連結也能關聯目錄：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ ln -s dir1 dir1-sym
[me@linuxbox playground]$ ls -l
total 16
...省略
</code></pre>
</div>

<h3 id="section-11">移動檔和目錄</h3>

<p>正如我們之前討論的，rm 命令被用來刪除檔和目錄。我們將要使用它
來清理一下我們的遊戲場。首先，刪除一個硬連結：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ rm fun-hard
[me@linuxbox playground]$ ls -l
total 12
...省略
</code></pre>
</div>

<p>結果不出所料。檔 fun-hard 消失了，檔 fun 的連結數從4減到3，正如
目錄清單第二欄位所示。下一步，我們會刪除檔 fun，僅為了娛樂，我們會包含”-i”
選項，看一個它的作用：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ rm -i fun
rm: remove regular file `fun'?
</code></pre>
</div>

<p>在提示符下輸入”y”，刪除檔。讓我們看一下 ls 的輸出結果。注意，fun-sym 發生了
什麼事? 因為它是一個符號連結，指向已經不存在的檔，連結已經壞了：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ ls -l
total 8
drwxrwxr-x 2 me  me     4096 2008-01-15 15:17 dir1
lrwxrwxrwx 1 me  me        4 2008-01-16 14:45 dir1-sym -&gt; dir1
drwxrwxr-x 2 me  me     4096 2008-01-15 15:17 dir2
lrwxrwxrwx 1 me  me        3 2008-01-15 15:15 fun-sym -&gt; fun
</code></pre>
</div>

<p>大多數 Linux 的發行版本本配置 ls 顯示損壞的連結。在 Fedora 系統中，壞的連結以閃爍的
紅色文本顯示！損壞連結的出現，並不危險，但是相當混亂。如果我們試著使用
損壞的連結，會看到以下情況：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ less fun-sym
fun-sym: No such file or directory
</code></pre>
</div>

<p>稍微清理一下現場。刪除符號連結：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ rm fun-sym dir1-sym
[me@linuxbox playground]$ ls -l
total 8
drwxrwxr-x 2 me  me    4096 2008-01-15 15:17 dir1
drwxrwxr-x 2 me  me    4096 2008-01-15 15:17 dir2
</code></pre>
</div>

<p>對於符號連結，有一點值得記住，執行的大多數檔操作是針對連結的物件，而不是連結本身。
而 rm 命令是個特例。當你刪除連結的時候，刪除連結本身，而不是連結的物件。</p>

<p>最後，我們將刪除我們的遊戲場。為了完成這個工作，我們將返回到
我們的家目錄，然後用 rm 命令加上選項(-r)，來刪除目錄 playground，
和目錄下的所有內容，包括子目錄：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox playground]$ cd
[me@linuxbox ~]$ rm -r playground
</code></pre>
</div>

<blockquote>

  <p>用 GUI 來創建符號連結</p>

  <p>檔案管理員 GNOME 和 KDE 都提供了一個簡單而且自動化的方法來創建符號連結。
在 GNOME 裡面，當拖動檔時，同時按下 Ctrl+Shift 按鍵會創建一個連結，而不是
複製（或移動）檔。在 KDE 中，無論什麼時候放下一個檔，會彈出一個小功能表，
這個功能表會提供複製，移動，或創建連結檔選項。</p>
</blockquote>

<h3 id="section-12">總結</h3>

<p>在這一章中，我們已經研究了許多基礎知識。我們得花費一些時間來全面的理解。
反復練習 playground 例題，直到你覺得它有意義。能夠良好的理解基本檔操作
命令和萬用字元，非常重要。空閒時，通過添加檔和目錄來拓展 playground 練習，
使用萬用字元來為各種各樣的操作命令指定檔。關於連結的概念，在剛開始接觸
時會覺得有點迷惑，花些時間來學習它們是怎樣工作的。它們能成為真正的救星。</p>
