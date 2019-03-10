<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Final</title>
    <link rel="stylesheet" href="main.css">
</head>


<body>
    <div class="container">
        <header>
            <img class="logo" src="image/LOGO.png" width="130px" height="112px">
            <nav>
                <ul>
                    <li><a href="index.html">Home</a></li>
                    <li><a>Entertainment</a>
                        <ul>
                            <li><a href="Video.html">Video</a></li>
                            <li><a href="Music.html">Music</a></li>
                            <li><a href="Art%20Works.html">Art Work</a></li>
                        </ul>
                    </li>
                    <li><a href="Blog.html">Blog</a></li>
                    <li><a href="About.html">About</a></li>
                    <li><a href="Contact.html">Contact</a></li>
                </ul>
            </nav>
        </header>
        <main>
            <div class="vidframe">
                <h2>President wishing a Happy New Year</h2>
                <video width="400" controls>
                    <source src="mov/Tashi%20Delek.mp4" type="video/mp4">
                </video>
                <h2>In support of Nepal Idol</h2>
                <video width="400" controls>
                    <source src="mov/Nepal%20Idol.mp4" type="video/mp4">
                </video>
                <h2>My Birth Place</h2>
                <video width="400" controls>
                    <source src="mov/Rising%20sun.mp4" type="video/mp4">
                </video>

            </div>



            <p class="pound"><a href="#">Back to Top</a></p>
        </main>
        <footer>
            <section class="social">
                Digidale Copy Right &copy; 2018 &ensp; &ensp; &ensp; &ensp; &ensp;&ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp; &ensp;
                <a href="https://twitter.com/swlama" target="_Blank"><img src="image/Icons/twitter.png" height="36" width="36" alt="twitter"></a>
                <a href="https://www.instagram.com/lama.dale/?hl=en" target="_Blank"><img src="image/Icons/instagram.png" height="36" width="36" alt="instagram"></a>
                <a href="https://www.facebook.com/Lamadale" target="_Blank"><img src="image/Icons/facebook.png" height="36" width="36" alt="facebook"></a>
                <a href="https://www.pinterest.com/" target="_Blank"><img src="image/Icons/pinterest.png" height="36" width="36" alt="pinterest"></a>
            </section>
        </footer>
        <script>
            var myIndex = 0;
            carousel();

            function carousel() {
                var i;
                var x = document.getElementsByClassName("mySlides");
                for (i = 0; i < x.length; i++) {
                    x[i].style.display = "none";
                }
                myIndex++;
                if (myIndex > x.length) {
                    myIndex = 1
                }
                x[myIndex - 1].style.display = "block";
                setTimeout(carousel, 2000); // Change image every 2 seconds
            }
        </script>
    </div>
</body>

</html>
