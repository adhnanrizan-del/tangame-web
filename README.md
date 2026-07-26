<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Tangame ♥️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #080808;
    color: white;
    font-family: Arial, sans-serif;
    overflow-x: hidden;
}

.heart {
    position: fixed;
    bottom: -30px;
    color: #ff5c8a;
    font-size: 20px;
    pointer-events: none;
    animation: floatHeart 8s linear forwards;
    z-index: 10;
}

@keyframes floatHeart {
    0% {
        transform: translateY(0) rotate(0);
        opacity: 0;
    }

    20% {
        opacity: 1;
    }

    100% {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

.hero,
.final {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 25px;
    position: relative;
    background-size: cover;
    background-position: center;
}

.hero {
    background:
        linear-gradient(
            rgba(0,0,0,.55),
            rgba(0,0,0,.9)
        ),
        url("PASTE_FIRST_PHOTO_HERE");
}

.final {
    background:
        linear-gradient(
            rgba(0,0,0,.65),
            rgba(0,0,0,.92)
        ),
        url("PASTE_FIFTH_PHOTO_HERE");
}

.hero-content,
.content {
    max-width: 900px;
    animation: fadeUp 1.5s ease;
}

.hero h1 {
    font-family: Georgia, serif;
    font-size: clamp(45px, 10vw, 90px);
    color: #ff789b;
    margin-bottom: 25px;
    text-shadow: 0 0 25px rgba(255,80,130,.5);
}

.hero p,
p {
    font-size: 18px;
    line-height: 2;
    color: #ddd;
}

.hero p {
    font-size: 20px;
    margin-bottom: 35px;
}

button {
    padding: 16px 32px;
    border: 0;
    border-radius: 50px;
    background: linear-gradient(
        45deg,
        #ff416c,
        #ff4b2b
    );
    color: white;
    font-size: 16px;
    cursor: pointer;
    transition: .3s;
    box-shadow: 0 0 20px rgba(255,65,108,.5);
}

button:hover {
    transform: scale(1.08);
}

section {
    min-height: 100vh;
    padding: 100px 8%;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

h2 {
    font-family: Georgia, serif;
    font-size: clamp(38px, 7vw, 60px);
    color: #ff789b;
    margin-bottom: 35px;
}

.apology {
    background: radial-gradient(circle, #29101b, #080808);
}

.beginning {
    background: radial-gradient(circle, #10251d, #080808);
}

.promises {
    background: radial-gradient(circle, #1c1028, #080808);
}

.promise-grid {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(210px, 1fr));
    gap: 20px;
    margin-top: 45px;
}

.promise {
    padding: 30px 20px;
    background: rgba(255,255,255,.07);
    border: 1px solid rgba(255,255,255,.15);
    border-radius: 20px;
    transition: .4s;
}

.promise:hover {
    transform: translateY(-10px);
    background: rgba(255,80,130,.15);
}

.promise h3 {
    color: #ff789b;
    margin-bottom: 15px;
    font-size: 21px;
}

.memories {
    background: #0d0d0d;
}

.gallery {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(200px, 1fr));
    gap: 18px;
    margin-top: 40px;
}

.gallery img {
    width: 100%;
    height: 300px;
    object-fit: cover;
    border-radius: 20px;
    transition: .5s;
    box-shadow: 0 10px 30px rgba(0,0,0,.5);
}

.gallery img:hover {
    transform: scale(1.05);
}

.final-message {
    font-size: 20px;
    margin-bottom: 35px;
}

#secretMessage {
    display: none;
    margin-top: 35px;
    padding: 30px;
    border-radius: 25px;
    background: rgba(255,70,120,.15);
    border: 1px solid rgba(255,120,160,.3);
    animation: fadeUp 1s ease;
}

#secretMessage h3 {
    color: #ff789b;
    font-size: 28px;
    margin-bottom: 20px;
}

footer {
    padding: 30px;
    text-align: center;
    color: #888;
    background: #050505;
}

@keyframes fadeUp {
    from {
        opacity: 0;
        transform: translateY(40px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@media(max-width:600px) {

    section {
        padding: 80px 20px;
    }

    p {
        font-size: 16px;
    }

    .gallery img {
        height: 260px;
    }
}
</style>
</head>

<body>

<section class="hero">

    <div class="hero-content">

        <h1>
            For My Tangame ♥️
        </h1>

        <p>
            This is not just a website...
            <br>
            This is my heart, speaking to you.
        </p>

        <button onclick="goTo('apology')">
            Open My Heart 💌
        </button>

    </div>

</section>


<section class="apology" id="apology">

    <div class="content">

        <h2>
            I'm Sorry, Tangame 💔
        </h2>

        <p>

            I know I have made mistakes.

            I know there were moments when I hurt you,
            disappointed you, or failed to understand
            what you needed from me.

            <br><br>

            For every time I made you feel unheard,
            unappreciated, or alone,

            <strong>
                I am truly sorry.
            </strong>

            <br><br>

            You deserved better from me.

            You deserved to have your feelings understood,
            your wishes respected, and your heart protected.

            <br><br>

            I cannot change the past...

            But I can change the way I love you
            from this moment forward.

        </p>

    </div>

</section>


<section class="beginning">

    <div class="content">

        <h2>
            Our New Beginning 🌱
        </h2>

        <p>

            Tangame,

            I don't want us to simply go back
            to how things were.

            <br><br>

            I want us to begin again.

            <br><br>

            Better.

            <br>

            Stronger.

            <br>

            With more understanding.

            <br><br>

            From now on,

            what you wish for,

            what makes you happy,

            and what matters to your heart

            will always matter to me.

            <br><br>

            I want to listen to you.

            I want to understand you.

            I want to make you feel loved.

            <br><br>

            <strong>
                Your wishes will always have a special
                place in my heart.
            </strong>

        </p>

    </div>

</section>


<section class="promises">

    <div class="content">

        <h2>
            My Promises To You 🤍
        </h2>

        <div class="promise-grid">

            <div class="promise">

                <h3>
                    👂 I Will Listen
                </h3>

                <p>
                    Your feelings will never be
                    unimportant to me.
                </p>

            </div>


            <div class="promise">

                <h3>
                    💭 I Will Understand
                </h3>

                <p>
                    I will try to understand your heart,
                    not just hear your words.
                </p>

            </div>


            <div class="promise">

                <h3>
                    ✨ Your Wishes Matter
                </h3>

                <p>
                    The things you wish for will always
                    matter to me.
                </p>

            </div>


            <div class="promise">

                <h3>
                    🤝 I Will Choose Us
                </h3>

                <p>
                    Even during difficult moments,
                    I will choose patience,
                    understanding, and us.
                </p>

            </div>

        </div>

    </div>

</section>


<section class="memories">

    <div class="content">

        <h2>
            Our Memories 📸
        </h2>

        <p>
            Every photo holds a memory.
            Every memory holds a piece of us.
        </p>


        <div class="gallery">

            <img src="PASTE_FIRST_PHOTO_HERE">

            <img src="PASTE_SECOND_PHOTO_HERE">

            <img src="PASTE_THIRD_PHOTO_HERE">

            <img src="PASTE_FOURTH_PHOTO_HERE">

            <img src="PASTE_FIFTH_PHOTO_HERE">

        </div>

    </div>

</section>


<section class="final">

    <div class="content">

        <h2>
            Tangame... ♥️
        </h2>

        <p class="final-message">

            I want to become the person who makes you
            feel loved, heard, valued, and safe.

            <br><br>

            I want to give you the little things
            you wished for.

            <br><br>

            I want to give you the love
            you deserve.

            <br><br>

            And I want to build the future
            we imagined together.

            <br><br>

            <strong>
                So...

                <br><br>

                Shall we begin again?
            </strong>

        </p>


        <button onclick="showMessage()">

            One Last Message For You 💖

        </button>


        <div id="secretMessage">

            <h3>
                My Tangame ❤️
            </h3>

            <p>

                I am sorry for everything I did
                that hurt you.

                <br><br>

                I don't promise that I will become perfect.

                But I promise that I will keep trying
                to become better.

                <br><br>

                Better for you.

                <br>

                Better for me.

                <br>

                Better for us.

                <br><br>

                <strong>
                    This is our new beginning. 🌙✨
                </strong>

                <br><br>

                I love you, Tangame. ❤️

            </p>

        </div>

    </div>

</section>


<footer>

    Made with love ❤️

    <br>

    For Tangame, from me.

</footer>


<script>

function goTo(id) {

    document
        .getElementById(id)
        .scrollIntoView({
            behavior: "smooth"
        });

}


function showMessage() {

    document
        .getElementById("secretMessage")
        .style.display = "block";

}


function createHeart() {

    const heart =
        document.createElement("div");

    heart.className = "heart";

    heart.innerHTML = "♥️";

    heart.style.left =
        Math.random() * 100 + "vw";

    heart.style.fontSize =
        (Math.random() * 20 + 15) + "px";

    heart.style.animationDuration =
        (Math.random() * 5 + 5) + "s";

    document.body.appendChild(heart);


    setTimeout(() => {

        heart.remove();

    }, 10000);

}


setInterval(createHeart, 600);

</script>

</body>

</html>