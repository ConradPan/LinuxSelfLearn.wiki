<h1 style="text-align:center">什麼是 shell</h1><br>
<p>一說到命令列，我們真正指的是 shell。shell 就是一個程式，它接受從鍵盤輸入的命令，
然後把命令傳遞給作業系統去執行。幾乎所有的 Linux 發行版本都提供一個名為 bash 的
來自 GNU 專案的 shell 程式。“bash” 是 “Bourne Again SHell” 的首字母縮寫，
所指的是這樣一個事實，bash 是最初 Unix 上由 Steve Bourne 寫成 shell 程式 sh 的增強版。</p>

<h3 id="section">終端模擬器</h3>

<p>當使用圖形化使用者介面時，我們需要另一個和 shell 交互的叫做終端模擬器的程式。
如果我們流覽一下桌面功能表，可能會找到一個。雖然在菜單裡它可能都
被簡單地稱為 “terminal”，但是 KDE 用的是 konsole , 而 GNOME 則使用 gnome-terminal。
還有其他一些終端模擬器可供 Linux 使用，但基本上，它們都完成同樣的事情，
讓我們能訪問 shell。也許，你可能會因為附加的一系列花俏功能而喜歡上某個終端。</p>

<h3 id="section-1">第一次按鍵</h3>

<p>好，開始吧。啟動終端模擬器！一旦它運行起來，我們應該看到一行像這樣的文字：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$
</code></pre>
</div>

<p>這叫做 shell 提示符，無論何時當 shell 準備好了去接受輸入時，它就會出現。然而，
它可能會以各種各樣的面孔顯示，這則取決於不同的 Linux 發行版本，
它通常包括你的用戶名@主機名稱，緊接著當前工作目錄（稍後會有更多介紹）和一個美元符號。</p>

<p>如果提示符的最後一個字元是“#”, 而不是“$”, 那麼這個終端會話就有超級使用者許可權。
這意味著，我們或者是以 root 用戶的身份登錄，或者是我們選擇的終端模擬器提供超級使用者（管理員）許可權。</p>

<p>假定到目前為止，所有事情都進行順利，那我們試著鍵入字元吧。在提示符下敲入
一些像下面一樣的亂七八糟的字元：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ kaekfjaeifj
</code></pre>
</div>

<p>因為這個命令沒有任何意義，所以 shell 會提示錯誤資訊，並讓我們再試一下：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>bash: kaekfjaeifj: command not found
[me@linuxbox ~]$
</code></pre>
</div>

<h3 id="section-2">命令歷史</h3>

<p>如果按下上箭頭按鍵，我們會看到剛才輸入的命令“kaekfjaeifj”重新出現在提示符之後。
這就叫做命令歷史。許多 Linux 發行版本默認保存最後輸入的500個命令。
按下下箭頭按鍵，先前輸入的命令就消失了。</p>

<h3 id="section-3">移動游標</h3>

<p>可借助上箭頭按鍵，來獲得上次輸入的命令。現在試著使用左右箭頭按鍵。
看一下怎樣把游標定位到命令列的任意位置？通過使用箭頭按鍵，使編輯命令變得輕鬆些。</p>

<h3 id="section-4">關於滑鼠和游標</h3>

<p>雖然，shell 是和鍵盤打交道的，但你也可以在終端模擬器裡使用滑鼠。X 視窗系統
（使 GUI 工作的底層引擎）內建了一種機制，支援快速拷貝和粘貼技巧。
如果你按下滑鼠左鍵，沿著文本拖動滑鼠（或者按兩下一個單詞）高亮了一些文本，
那麼這些高亮的文本就被拷貝到了一個由 X 管理的緩衝區裡面。然後按下滑鼠中鍵，
這些文本就被粘貼到游標所在的位置。試試看。</p>

<p>注意： 不要在一個終端視窗裡使用 Ctrl-c 和 Ctrl-v 快速鍵來執行拷貝和粘貼操作。
它們不起作用。對於 shell 來說，這兩個控制代碼有著不同的含義，它們在早於 
Microsoft Windows （定義複製粘貼的含義）許多年之前就賦予了不同的意義。</p>

<p>你的圖形桌面環境（像 KDE 或 GNOME），努力想和 Windows 一樣，可能會把它的聚焦策略
設置成“按一下聚焦”。這意味著，為了讓視窗聚焦（變成使用中視窗）你需要按一下它。
這與“聚焦跟隨著滑鼠”的傳統 X 行為不同，傳統 X 行為是指只要把滑鼠移動到一個視窗的上方。
它能接受輸入， 但是直到你按一下視窗之前它都不會成為前端視窗。
設置聚焦策略為“聚焦跟隨著滑鼠”，可以使拷貝和粘貼更方便易用。嘗試一下。
我想如果你試了一下你會喜歡上它的。你能在視窗管理器的配置程式中找到這個設置。</p>

<h3 id="section-5">試試運行一些簡單命令</h3>

<p>現在，我們學習了怎樣輸入命令，那我們執行一些簡單的命令吧。第一個命令是 date。
這個命令顯示系統當前時間和日期。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ date
Thu Oct 25 13:51:54 EDT 2007
</code></pre>
</div>

<p>一個相關聯的命令，cal，它預設顯示當前月份的日曆。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ cal
October 2007
Su Mo Tu We Th Fr Sa
1 2 3 4 5 6
7 8 9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28 29 30 31
</code></pre>
</div>

<p>查看磁片剩餘空間的數量，輸入 df:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ df
Filesystem           1K-blocks      Used Available Use% Mounted on
/dev/sda2             15115452   5012392   9949716  34% /
/dev/sda5             59631908  26545424  30008432  47% /home
/dev/sda1               147764     17370   122765   13% /boot
tmpfs                   256856         0   256856    0% /dev/shm
</code></pre>
</div>

<p>同樣地，顯示空閒記憶體的數量，輸入命令 free。</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ free
total       used       free     shared    buffers     cached
Mem:       2059676     846456    1213220          0
44028      360568
-/+ buffers/cache:     441860    1617816
Swap:      1042428          0    1042428
</code></pre>
</div>

<h3 id="section-6">結束終端會話</h3>

<p>我們可以通過關閉終端模擬器視窗，或者是在 shell 提示符下輸入 exit 命令來終止一個終端會話：</p>

<div class="highlighter-rouge"><pre class="highlight"><code>[me@linuxbox ~]$ exit
</code></pre>
</div>

<h3 id="section-7">幕後控制台</h3>

<p>即使終端模擬器沒有運行，在後臺仍然有幾個終端會話運行著。它們叫做虛擬終端
或者是虛擬控制台。在大多數 Linux 發行版本中，這些終端會話都可以通過按下
Ctrl-Alt-F1 到 Ctrl-Alt-F6 訪問。當一個會話被訪問的時候，
它會顯示登錄提示框，我們需要輸入用戶名和密碼。要從一個虛擬控制台轉換到另一個，
按下 Alt 和 F1-F6(中的一個)。返回圖形桌面，按下 Alt-F7。</p>

<h3 id="section-8">拓展閱讀</h3>

<ul>
  <li>
    <p>想瞭解更多關於 Steve Bourne 的故事，Bourne Shell 之父，讀一下這篇文章：</p>

    <p><a href="http://en.wikipedia.org/wiki/Steve_Bourne">http://en.wikipedia.org/wiki/Steve_Bourne</a></p>
  </li>
  <li>
    <p>這是一篇關於在電腦領域裡，shells 概念的文章：</p>

    <p><a href="http://en.wikipedia.org/wiki/Shell_(computing)">http://en.wikipedia.org/wiki/Shell_(computing)</a></p>
  </li>
</ul>
