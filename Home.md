<h1 class="title page-title"><span property="schema:name" class="field field--name-title field--type-string field--label-hidden">Excat for Java</span>
</h1>
<img alt="Excat for Java" src="https://github.com/ipride-jp/excat-dumpstack/wiki/images/products-img01.gif">
<h2 class="sub-title">障害対応の現状</h2>
<p><img alt="障害対応の現状" src="https://github.com/ipride-jp/excat-dumpstack/wiki/images/Excat_for_Java.png"></p>

<section class="sub-content">
<h2 class="sub-title">Excatを適用すると・・・</h2>
<p><img alt="Excatを適用すると・・・" src="https://github.com/ipride-jp/excat-dumpstack/wiki/images/Excat_for_Java_2.png"></p>
</section>
<section class="sub-content">
<h2 class="sub-title">Excat for Javaの概要</h2>
<ul class="li-gaiyo">
<li>指定したトリガー条件（例外、メソッド呼出）の発生ならびに外部シグナルを契機に、スタック情報、メソッドのパラメータ、ローカル変数、インスタンスを瞬時に取得します。</li>
<li>取得情報を見やすい形で表示するビューアを提供します（ソースコード、もしくはバイトコードとの対応表示も可能）。</li>
</ul>
</section>
<section class="sub-content">
<h2 class="sub-title">(2)	EXCAT FOR JAVAの構成</h2>
Excat for Javaは以下2つのソフトウェアから構成されます。
<ul class="li-gaiyo">
<li>情報取得ツール(DumpStack)<br/>
→Javaアプリケーションを常駐監視し、障害発生時にスタックトレース情報をダンプします。
</li>
<li>
監視設定&情報分析ツール(ConfigEditor&ErrorAnalyzer)<br/>
→情報取得ツール(DumpStack)に対し、何を障害と見なすかを設定します。また、情報取得ツール(DumpStack)がダンプしたスタックトレース情報を分析します。
</li></ul>
<p><img alt="障害対応の現状" src="https://github.com/ipride-jp/excat-dumpstack/wiki/images/structure.png"></p>
</section>
<section class="sub-content"><h2 class="sub-title">Excat for Java適用効果</h2>

<table class="product-line-list"><tbody><tr><th>障害解析時の問題点</th>
			<th colspan="2">Excat for Java適用効果</th>
		</tr><tr><td>ログの不足</td>
			<td>監視対象の例外やエラーが発生した時点で、該当スタックトレース及び関連するオブジェクトのスナップショットを取得します。<br>
			メソッドの引数、オブジェクトの属性や変数、コレクションの中身まで取得できるため、「デバッグログが足りない！」という状況にはもうおちいりません。</td>
			<td>⇒&nbsp;障害再現までのコストを大幅に削減！</td>
		</tr><tr><td>環境依存</td>
			<td>データ、設定条件、システム構成、発生タイミングに依存して発生する障害に対し適確な情報取得ができます。</td>
			<td>⇒&nbsp;開発環境での再現を待たずとも、原因特定の可能性が高まります！</td>
		</tr><tr><td>ログを容易に追加できない</td>
			<td>監視対象の設定はいつでも自由に変更できます。ログ出力のコードを追加したモジュールを本番検証環境に再リリースするといった作業は必要ありません。</td>
			<td>⇒&nbsp;APサーバー再起動不要で容易にログの追加が可能！</td>
		</tr><tr><td>余計なログが多い</td>
			<td>監視対象の例外やエラーに関連する情報だけがスナップショットに保存されるので、大量のログの中から障害のログだけを特定して抜き出す作業はもう必要ありません。</td>
			<td>⇒&nbsp;余計なログから解放され、より原因特定が容易に！</td>
		</tr></tbody></table><p><a name="excat-download" id="excat-download"></a></p>
</section>
<h2 class="sub-title">説明資料ダウンロード</h2>

<ul class="li-square"><li><a class="menu-item__link" href="https://github.com/ipride-jp/excat-document/blob/master/02_%E3%83%91%E3%83%B3%E3%83%95%E3%83%AC%E3%83%BC%E3%83%88/excat%20for%20Java%203.0%E3%83%91%E3%83%B3%E3%83%95%E3%83%AC%E3%83%BC%E3%83%88.pdf" type="application/pdf; length=347656">excat.pdf</a>&nbsp;(340KB)</li>
</ul><p><a href="http://www.adobe.com/jp/products/acrobat/readstep2.html" target="_blank"><img alt="Adobe Readerのダウンロード" border="0" src="https://www.adobe.com/images/shared/download_buttons/get_adobe_reader.gif"></a>Adobe® Reader®(Acrobat Reader)のダウンロード</p>