<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tetsuya Shimokawa | Official Portfolio</title>
    
    <style>
        /* 【全共通リセット】 */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Helvetica Neue', Arial, 'Hiragino Kaku Gothic ProN', sans-serif;
            scroll-behavior: smooth;
        }

        /* 【背景と文字】 */
        body {
            background-color: #080a0f;
            color: #f3f4f6;
            line-height: 1.8;
            overflow-x: hidden;
        }

        /* 【メニューバー】 */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 20px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(8, 10, 15, 0.85);
            backdrop-filter: blur(12px);
            z-index: 1000;
            border-bottom: 1px solid rgba(255, 255, 255, 0.03);
        }

        .logo {
            font-size: 1.4rem;
            font-weight: 800;
            letter-spacing: 2px;
            color: #ffb703;
        }

        nav a {
            color: #9ca3af;
            text-decoration: none;
            margin-left: 30px;
            font-size: 0.9rem;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #ffb703;
        }

        /* 【セクション共通】 */
        section {
            padding: 120px 10%;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .section-title {
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 60px;
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 0;
            width: 60px;
            height: 4px;
            background: linear-gradient(90deg, #ffb703, #fb8500);
            border-radius: 2px;
        }

        /* 【メインビジュアル】 */
        #hero {
            background: radial-gradient(circle at 80% 30%, rgba(255, 183, 3, 0.08), transparent 50%),
                        radial-gradient(circle at 10% 80%, rgba(251, 133, 0, 0.05), transparent 50%);
        }

        #hero h1 {
            font-size: 4.5rem;
            font-weight: 900;
            line-height: 1.2;
            margin-bottom: 25px;
        }

        #hero h1 span {
            background: linear-gradient(45deg, #ffb703, #fb8500);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        #hero p {
            font-size: 1.2rem;
            color: #9ca3af;
            max-width: 650px;
            margin-bottom: 40px;
        }

        .btn {
            display: inline-block;
            padding: 16px 40px;
            background: linear-gradient(45deg, #ffb703, #fb8500);
            color: #080a0f;
            font-weight: 700;
            text-decoration: none;
            border-radius: 4px;
            box-shadow: 0 4px 15px rgba(255, 183, 3, 0.2);
            transition: all 0.3s ease;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 25px rgba(255, 183, 3, 0.4);
        }

        /* 【2カラムレイアウト】 */
        .grid-2col {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .story-text p {
            margin-bottom: 25px;
            color: #d1d5db;
            font-size: 1.05rem;
        }

        /* 【オーディオ・YouTube枠】 */
        .media-placeholder {
            background: #121620;
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            padding: 40px;
            text-align: center;
            position: relative;
            overflow: hidden;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        /* YouTubeスマホハミ出し防止プロ仕様 */
        .video-box {
            width: 100%;
            aspect-ratio: 16 / 9;
            background: #000;
            border-radius: 8px;
            position: relative;
            overflow: hidden;
            margin-bottom: 20px;
            border: 1px solid rgba(255,183,3,0.2);
        }

        .video-box iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: none;
        }

        /* 【3カラムレイアウト】 */
        .grid-3col {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .card {
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid rgba(255, 255, 255, 0.04);
            padding: 40px;
            border-radius: 8px;
            transition: all 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: rgba(255, 183, 3, 0.3);
        }

        .card .tag {
            font-size: 0.75rem;
            color: #ffb703;
            letter-spacing: 2px;
            font-weight: 700;
            margin-bottom: 10px;
            display: block;
        }

        .card h3 {
            font-size: 1.4rem;
            color: #fff;
            margin-bottom: 15px;
        }

        .card p {
            color: #9ca3af;
            font-size: 0.95rem;
        }

        /* 【アニメーション用】 */
        .fade-in {
            opacity: 0;
            transform: translateY(40px);
            transition: opacity 1s cubic-bezier(0.215, 0.610, 0.355, 1), transform 1s cubic-bezier(0.215, 0.610, 0.355, 1);
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* 【フッター】 */
        footer {
            text-align: center;
            padding: 40px;
            color: #4b5563;
            font-size: 0.85rem;
            border-top: 1px solid rgba(255, 255, 255, 0.03);
        }

        /* 【スマホ対応設定】 */
        @media (max-width: 900px) {
            .grid-2col { grid-template-columns: 1fr; gap: 40px; }
            #hero h1 { font-size: 2.8rem; }
            section { padding: 80px 6%; }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">T.SHIMOKAWA</div>
        <nav>
            <a href="#hero">Top</a>
            <a href="#story">Story</a>
            <a href="#music">Music</a>
            <a href="#youtube">YouTube</a>
            <a href="#action">Action</a>
        </nav>
    </header>

    <section id="hero">
        <h1 class="fade-in">言葉とビートで、<br><span>世界を動かす。</span></h1>
        <p class="fade-in">北九州を拠点に活動する音楽家・クリエイター、下川徹也。ロックの衝動、千羽鶴に込めた平和への祈り、 tenderly and strongly...。音楽と映像の力で、人と地域、速度世界を繋ぐ挑戦の軌跡。</p>
        <div class="fade-in">
            <a href="#music" class="btn">表現に触れる</a>
        </div>
    </section>

    <section id="story">
        <h2 class="section-title fade-in">My Identity</h2>
        <div class="grid-2col">
            <div class="story-text fade-in">
                <p><strong>音楽は、言葉の壁を超える最高のツール。</strong></p>
                <p>北九州で生まれ育ち、ドラムのスティックを握り、声を枯らしてメッセージを紡いできた音楽家としての人生。おれの根底にあるのはいつでも「ロックの精神」と「泥臭いまでの熱量」です。</p>
                <p>フィンランドへ千羽鶴を届けるプロジェクトの際も、言葉だけでは伝わりきらない魂の対話を、音楽という共通言語が強力に後押ししてくれました。スタジオを運営し、地元のバンドマンや若者を応援するのも、北九州のカルチャーを世界に誇れるものにしたいという強いこだわりがあるからです。</p>
            </div>
            <div class="card fade-in" style="background: linear-gradient(135deg, rgba(255,183,3,0.05), rgba(251,133,0,0.05));">
                <h3>Music & Peace</h3>
                <p style="color: #9ca3af;">「誰かの心に深く突き刺さる音を鳴らすこと。それは巡り巡って、他者を思いやる平和への第一歩になる。」そう信じて、スタジオのミキサー前でも、ステージの上でも命を燃やしています。</p>
            </div>
        </div>
    </section>

    <section id="music" style="background: rgba(255,255,255,0.01);">
        <h2 class="section-title fade-in">Music Works</h2>
        <div class="grid-2col">
            <div class="media-placeholder fade-in">
                <h3 style="margin-bottom: 20px;">最新リリース / トラック</h3>
                <div style="background: #080a0f; padding: 20px; border-radius: 8px; display: flex; align-items: center; justify-content: space-between; margin-bottom: 15px;">
                    <span style="color: #ffb703; font-weight: bold;">▶ Track 01. 北九州の空から</span>
                    <span style="color: #4b5563; font-size: 0.85rem;">04:15</span>
                </div>
                <div style="background: #080a0f; padding: 20px; border-radius: 8px; display: flex; align-items: center; justify-content: space-between;">
                    <span>▶ Track 02. Peace Beat (Live Version)</span>
                    <span style="color: #4b5563; font-size: 0.85rem;">05:32</span>
                </div>
            </div>
            <div class="story-text fade-in">
                <p><strong>スタジオ・サウンドプロデュース</strong></p>
                <p>プレイヤーとしての活動に加え、北九州のスタジオからハイクオリティなサウンドを発信。レコーディング、ミキシング、楽曲提供まで幅広く手掛け、地元の音楽シーンの底上げを担っています。</p>
                <p>激しいビートから、胸を締め付けるメロディまで、下川徹也にしか作れない「人間の温度が通った音」を追求し続けています。</p>
            </div>
        </div>
    </section>

    <section id="youtube">
        <h2 class="section-title fade-in">YouTube Channel</h2>
        <div class="grid-2col" style="direction: rtl;">
            <div style="direction: ltr;" class="media-placeholder fade-in">
                <div class="video-box">
                    <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" title="YouTube video player" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
                </div>
                <h4>【フィンランド渡航記】北九州から世界へ届ける祈り</h4>
            </div>
            <div style="direction: ltr;" class="story-text fade-in">
                <p><strong>動画でリアルを届ける「てっちゃんねる」</strong></p>
                <p>音楽の裏側、フィンランドでの熱い挑戦ドキュメンタリー、ゲストとの対談、そして北九州の街の魅力を等身大の言葉で配信中。</p>
                <p>「綺麗にまとまった嘘のコンテンツはいらない。泥臭くても、挑戦して失敗して、それでも笑って前を向くリアルな姿を見てほしい。」動画を通じて、一歩を踏み出せない誰かの背中を強く叩く発信を続けています。</p>
            </div>
        </div>
    </section>

    <section id="action" style="background: rgba(255,255,255,0.01);">
        <h2 class="section-title fade-in">Other Actions</h2>
        <div class="grid-3col">
            <div class="card fade-in">
                <span class="tag">Studio Management</span>
                <h3>音楽スタジオ運営</h3>
                <p>北九州の音楽の聖地として、若い才能が集まる場所を解放。機材の貸出だけでなく、メンターとしてバンドマンの相談にも乗る兄貴分としての活動。</p>
            </div>
            <div class="card fade-in">
                <span class="tag">Crowdfunding</span>
                <h3>世界平和プロジェクト</h3>
                <p>北九州市民の祈りをのせた千羽鶴を背負いフィンランドへ。クラウドファンディングを成功させ、現地での国際交流を実現した圧倒的な行動力。</p>
            </div>
            <div class="card fade-in">
                <span class="tag">Live Support</span>
                <h3>N9S ROCK MUSEUM</h3>
                <p>ライブハウスや地域のカルチャーを守るための支援イベントの企画。音楽の火を絶対に消さないための継続的なインフラ支援。</p>
            </div>
        </div>
    </section>

    <footer>
        &copy; 2026 Tetsuya Shimokawa. All Rights Reserved.
    </footer>

    <script>
        const observerOptions = {
            root: null,
            rootMargin: '0px',
            threshold: 0.1
        };

        const callback = (entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        };

        const observer = new IntersectionObserver(callback, observerOptions);
        document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
    </script>

</body>
</html>
