...html
‎
‎&lt;!DOCTYPE html&gt;
‎
‎&lt;html lang="bn"&gt;
‎
‎&lt;head&gt;
‎
‎&lt;meta charset="UTF-8"&gt;
‎
‎&lt;title&gt; কয়েন কালেক্টর গেম&lt;/title&gt; &lt;style&gt;
‎
‎body { text-align: center; font-family:
‎
‎sans-serif; margin-top: 50px; }
‎
‎#coin { width: 100px; height: 100px;
‎
‎background: gold; border-radius: 50%; bold; margin: 20px auto; cursor: pointer; }
‎
‎line-height: 100px; font-size: 20px; font-weight:
‎
‎&lt;/style&gt;
‎
‎&lt;/head&gt;
‎
‎&lt;body&gt;
‎
‎&lt;h1&gt;ক্লিক করে কয়েন জমান! &lt;/h1&gt;
‎
‎&lt;div id="coin"&gt;ক্লিক করুন&lt;/div&gt; &lt;p&gt; মোট কয়েন: &lt;span
‎
‎id="score"&gt;0&lt;/span&gt;&lt;/p&gt;
‎
‎&lt;script&gt;
‎
‎let score = 0;
‎
‎const coin =
‎
‎document.getElementById('coin');
‎
‎const scoreDisplay
‎document.getElementById('coin'); const score Display = document.getElementById('score');
‎
‎coin.addEventListener('click', () =&gt; { score++;
‎
‎scoreDisplay.textContent = score;
‎
‎});
‎
‎&lt;/script&gt;
‎
‎&lt;/body&gt;
‎
‎&lt;/html&gt;
‎