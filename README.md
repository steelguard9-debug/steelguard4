<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>STEEL GUARD WINDOWS and DOORS</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body{
    background:#f8f9fa;
    color:#333333;
}

/* HEADER */

header{
    background:linear-gradient(135deg, #1e293b, #0f172a);
    color:#f8fafc;
    text-align:center;
    padding:40px 20px;
    border-bottom: 4px solid #0ea5e9;
}

header h1{
    font-size:42px;
    font-weight: 700;
    letter-spacing: 1px;
}

header p{
    margin-top:12px;
    font-size:18px;
    color:#94a3b8;
    font-weight: 300;
}

/* NAVBAR */

nav{
    background:#1e293b;
    padding:0;
    text-align:center;
    position:sticky;
    top:0;
    z-index:1000;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

nav a{
    color:#e2e8f0;
    text-decoration:none;
    margin:0;
    padding: 20px 25px;
    display: inline-block;
    font-size:16px;
    font-weight: 500;
    transition:0.3s ease;
}

nav a:hover{
    color:#ffffff;
    background:#334155;
}

/* HERO SECTION */
.hero{
    height:45vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    position: relative;
    
    /* Simplified path: since it's in the same folder, just use the file name */
    background: url("image 12.png");
    
    background-size:cover;
    background-position:center;
    background-repeat:no-repeat;
}

/* Dark elegant overlay over your custom background image to keep typography clearly readable */
.hero::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    background: rgba(15, 23, 42, 0.7);
    z-index: 1;
}

.hero-content{
    position: relative;
    z-index: 2;
    color: #ffffff;
    padding: 0 20px;
}

.hero-content h2{
    font-size:52px;
    font-weight: 700;
}

.hero-content p{
    margin-top:15px;
    font-size:22px;
    color: #cbd5e1;
    font-weight: 300;
}

.hero-btn{
    display:inline-block;
    margin-top:30px;
    padding:12px 35px;
    background:#0ea5e9;
    color:white;
    text-decoration:none;
    border-radius:6px;
    font-size:18px;
    font-weight: 600;
    transition:0.3s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: 0 4px 6px -1px rgba(14, 165, 233, 0.3);
}

.hero-btn:hover{
    background:#38bdf8;
    transform: translateY(-2px);
    box-shadow: 0 10px 15px -3px rgba(14, 165, 233, 0.4);
}

/* SECTION */

.section{
    padding:80px 10%;
}

.section h2{
    text-align:center;
    font-size:36px;
    color:#1e293b;
    margin-bottom:40px;
    font-weight: 700;
}

/* ABOUT */

.about{
    text-align:center;
    font-size:19px;
    line-height:1.8;
    color: #475569;
    max-width: 800px;
    margin: 0 auto;
}

/* PRODUCTS */

.products{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:35px;
    margin-top:40px;
}

.card{
    background:white;
    border-radius:12px;
    overflow:hidden;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
    transition:0.4s cubic-bezier(0.4, 0, 0.2, 1);
    border: 1px solid #e2e8f0;
}

.card:hover{
    transform:translateY(-8px);
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
    border-color: #0ea5e9;
}

.card img{
    width:100%;
    height:400px;
    object-fit:contain;
    background:#f8fafc;
    padding:15px;
    border-bottom: 1px solid #e2e8f0;
}

.card h3{
    text-align:center;
    padding:20px 15px 5px;
    color:#1e293b;
    font-size:24px;
    font-weight: 600;
}

.card p{
    padding:0 20px 25px;
    text-align:center;
    font-size:16px;
    color: #64748b;
}

.price{
    color:#0ea5e9;
    font-weight: 600;
    font-size: 18px;
    background: #f0f9ff;
    padding: 4px 10px;
    border-radius: 4px;
    display: inline-block;
    margin-top: 5px;
}

/* SERVICES */

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:30px;
}

.service-box{
    background:white;
    color:#333333;
    padding:40px 30px;
    border-radius:12px;
    text-align:center;
    border: 1px solid #e2e8f0;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
    transition:0.3s ease;
}

.service-box h3{
    color: #1e293b;
    font-size: 22px;
    margin-bottom: 12px;
}

.service-box p{
    color: #64748b;
    font-size: 16px;
    line-height: 1.5;
}

.service-box:hover{
    background:#1e293b;
    color:white;
    transform: translateY(-4px);
}

.service-box:hover h3{
    color: #0ea5e9;
}

.service-box:hover p{
    color: #94a3b8;
}

/* CONTACT */

.contact-buttons{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:20px;
    margin-top:40px;
}

.contact-buttons a{
    text-decoration:none;
    color:#1e293b;
    background:white;
    padding:16px 28px;
    border-radius:8px;
    font-size:16px;
    font-weight: 500;
    border: 1px solid #cbd5e1;
    transition:0.3s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: 0 2px 4px rgba(0,0,0,0.02);
}

.contact-buttons a:hover{
    background:#1e293b;
    color:white;
    border-color: #1e293b;
    transform:scale(1.03);
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}

/* FOOTER */

footer{
    background:#1e293b;
    color:#94a3b8;
    text-align:center;
    padding:35px 20px;
    margin-top:60px;
    border-top: 4px solid #0ea5e9;
}

footer p{
    margin:6px 0;
    font-size: 15px;
}

/* MOBILE */

@media(max-width:768px){

nav{
    display: flex;
    flex-direction: column;
}

nav a{
    padding: 15px;
    width: 100%;
    border-bottom: 1px solid #334155;
}

.hero-content h2{
    font-size:36px;
}

.hero-content p{
    font-size:18px;
}

.card img{
    height:320px;
}

.section{
    padding: 50px 5%;
}

}

/* DROPDOWN NAVBAR */

.dropdown{
    display:inline-block;
    position:relative;
}

.dropbtn{
    background:transparent;
    color:#e2e8f0;
    border:none;
    font-size:16px;
    font-weight: 500;
    cursor:pointer;
    padding: 20px 25px;
    transition: 0.3s;
}

.dropbtn:hover, .dropdown:hover .dropbtn{
    color:#ffffff;
    background:#334155;
}

.dropdown-content{
    display:none;
    position:absolute;
    background:white;
    min-width:240px;
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
    border-radius:0 0 8px 8px;
    overflow:hidden;
    z-index:1000;
    border: 1px solid #e2e8f0;
    border-top: 3px solid #0ea5e9;
}

.dropdown-content a{
    display:block;
    color:#333333;
    padding:12px 20px;
    text-decoration:none;
    text-align:left;
    width: 100%;
    border-bottom: 1px solid #f1f5f9;
    background: white;
}

.dropdown-content a:hover{
    background:#f0f9ff;
    color:#0ea5e9;
}

.dropdown:hover .dropdown-content{
    display:block;
}

/* SPECIAL OFFER BOX */

.single-offer{
    background:linear-gradient(135deg, #0f172a, #1e293b);
    color:white;
    text-align:center;
    padding:60px 30px;
    border-radius:16px;
    box-shadow:0 20px 25px -5px rgba(0, 0, 0, 0.15);
    border: 1px solid #334155;
}

.single-offer h2{
    font-size:42px;
    margin-bottom:15px;
    color: #38bdf8;
}

.single-offer h3{
    font-size:28px;
    margin-bottom:15px;
    font-weight: 400;
    color: #e2e8f0;
}

.offer-text{
    font-size:20px;
    color: #94a3b8;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.offer-discount{
    font-size:75px;
    font-weight:800;
    color:#38bdf8;
    margin:15px 0;
    text-shadow: 0 4px 12px rgba(56, 189, 248, 0.2);
}

.offer-note{
    font-size:18px;
    margin-bottom:30px;
    color: #cbd5e1;
}

.offer-btn{
    display:inline-block;
    padding:14px 40px;
    background:#0ea5e9;
    color:white;
    text-decoration:none;
    border-radius:6px;
    font-size:18px;
    font-weight:600;
    transition:0.3s ease;
    box-shadow: 0 4px 6px rgba(14, 165, 233, 0.2);
}

.offer-btn:hover{
    background:#38bdf8;
    transform: translateY(-2px);
    box-shadow: 0 10px 15px rgba(14, 165, 233, 0.3);
}

/* COMMENTS SECTION */

.comments{
    padding:40px 0;
    background:transparent;
    max-width: 700px;
    margin: 0 auto;
}

.section-title{
    text-align:center;
    color:#1e293b;
    margin-bottom:40px;
    font-size:36px;
    font-weight: 700;
}

/* FORM */

.comment-form{
    width:100%;
    margin-bottom:40px;
    background: white;
    padding: 30px;
    border-radius: 12px;
    border: 1px solid #e2e8f0;
    box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
}

.comment-form input,
.comment-form textarea{
    width:100%;
    padding:14px;
    margin-bottom:15px;
    border:1px solid #cbd5e1;
    border-radius:6px;
    background:#ffffff;
    color:#333333;
    font-size:16px;
    resize:none;
    transition: 0.3s;
}

.comment-form input:focus,
.comment-form textarea:focus{
    border-color: #0ea5e9;
    outline: none;
    box-shadow: 0 0 0 3px rgba(14, 165, 233, 0.1);
}

.comment-form button{
    width:100%;
    padding:14px;
    border:none;
    border-radius:6px;
    background:#1e293b;
    color:white;
    font-size:18px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.3s;
}

.comment-form button:hover{
    background:#0ea5e9;
}

/* COMMENT LIST */
.comment-list {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 20px;
    
    /* NEW STYLES TO FIX THE LENGTH */
    max-height: 150px;        /* Limits the maximum height of the comment block */
    overflow-y: auto;         /* Adds a vertical scrollbar when comments overflow */
    padding-right: 4px;       /* Spacing so the scrollbar doesn't cover text */
}
/* COMMENT BOX */

.comment-box{
    background:white;
    padding:25px;
    border-radius:12px;
    border-left:5px solid #0ea5e9;
    box-shadow:0 4px 6px -1px rgba(0,0,0,0.05);
    border-top: 1px solid #e2e8f0;
    border-right: 1px solid #e2e8f0;
    border-bottom: 1px solid #e2e8f0;
}

.comment-top{
    display:flex;
    align-items:center;
    gap:15px;
    margin-bottom:15px;
}

/* PROFILE */

.profile{
    width:46px;
    height:46px;
    border-radius:50%;
    background:#0ea5e9;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:20px;
    font-weight:bold;
    color:white;
}

.comment-box h3{
    margin:0;
    color:#1e293b;
    font-size: 18px;
}

.comment-box span{
    color:#64748b;
    font-size:13px;
}

.comment-box p{
    color:#475569;
    line-height:1.6;
    font-size: 16px;
}


/* NEXT & PREVIOUS BUTTONS */

.prev,
.next{
    cursor:pointer;
    position:absolute;
    top:50%;
    padding:14px 18px;
    color:white;
    font-size:24px;
    font-weight:bold;
    background:rgba(15, 23, 42, 0.6);
    transform:translateY(-50%);
    user-select:none;
    border-radius:6px;
    transition: 0.3s;
}

.next{
    right:10px;
}

.prev{
    left:10px;
}

.prev:hover,
.next:hover{
    background:#0ea5e9;
}

/* ANIMATION */

.fade{
    animation:fade 0.8s;
}

@keyframes fade{
    from{opacity:0.5}
    to{opacity:1}
}

</style>
</head>

<body>

<!-- HEADER -->

<header>
    <h1>STEEL GUARD WINDOWS and DOORS</h1>

    <p>
        Manufacturing Premium Steel Windows & Doors
    </p>
</header>

<!-- NAVBAR -->

<nav>

    <a href="#home">Home</a>

    <a href="#about">About</a>

    <!-- DOORS DROPDOWN -->

    <div class="dropdown">

        <button class="dropbtn">
            Doors ▼
        </button>

        <div class="dropdown-content">

            <a href="NORMAL.html" target="_blank">Mother & sun Doors</a>


            <a href="Glass_doors.html" target="_blank">Glass Doors</a>



       <a href="Twin doors.html" target="_blank">Twin Doors</a>


                  <a href="Single_door.html" target="_blank">Single Doors</a>

                            <a href="Luxury doors.html" target="_blank">Luxury Doors</a>

                              <a href="MOBH .html" target="_blank">MOBH Doors</a>

                             <a href="BH SD doors.html" target="_blank">BH SD Doors</a>

                  <a href="Luxury AL doors.html" target="_blank">Luxury Aluminium Doors</a>

        </div>

    </div>

    <a href="#services">Services</a>

    <a href="#contact">Contact</a>

 <a href="#comment">Comments</a>

</nav>

<!-- HERO -->

<section class="hero" id="home">

    <div class="hero-content">

        <h2>Modern Steel Windows & Door Solutions</h2>

        <p>
            Strong Protection | Stylish Design | Trusted Quality
        </p>

        <a href="#contact" class="hero-btn">
            Contact Us
        </a>

    </div>

</section>

<!-- ABOUT -->

<section class="section" id="about">

    <h2>About Company</h2>

    <p class="about">

        STEEL GUARD WINDOWS and DOORS is a trusted manufacturing company
        for premium quality steel windows and doors. We provide modern
        designs, strong security, custom manufacturing, installation,
        and customer support for homes, offices, apartments, and industries.

    </p>

</section>

<!-- 1 PRODUCTS -->

<section class="section" id="products">

    <h2>Our Windows </h2>

    <div class="products">

        <!-- PRODUCT 1 -->

        <div class="card" onclick="showPrice(this,'180/150')">

            <img src="C:\Users\jeeva\Downloads\New folder\1.jpeg">

            <h3> SG 180 </h3>

            <p class="details">
                Click to view details 
            </p>

        </div>

        <!-- PRODUCT 2 -->

        <div class="card" onclick="showPrice(this,'120/125')">

            <img src="C:\Users\jeeva\Downloads\New folder\2.jpeg">

            <h3> SG 120 </h3>

            <p class="details">
                               Click to view details 
            </p>

        </div>

        <!-- PRODUCT 3 -->

        <div class="card" onclick="showPrice(this,'160/150')">

            <img src="C:\Users\jeeva\Downloads\New folder\3.jpeg">

            <h3> SG 150 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>

			 <!-- PRODUCT 4 -->

        <div class="card" onclick="showPrice(this,'160/150')">

            <img src="C:\Users\jeeva\Downloads\New folder\4.jpeg">

            <h3> SG 150 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>



<!-- PRODUCT 5 -->

        <div class="card" onclick="showPrice(this,'135/190')">

            <img src="C:\Users\jeeva\Downloads\New folder\A1.jpeg">

            <h3> SG 190 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>




<!-- PRODUCT 6 -->

        <div class="card" onclick="showPrice(this,'150/120')">

            <img src="C:\Users\jeeva\Downloads\New folder\A2.jpeg">

            <h3> SG 150 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>




<!-- PRODUCT 7 -->

        <div class="card" onclick="showPrice(this,'150/135')">

            <img src="C:\Users\jeeva\Downloads\New folder\A3.jpeg">

            <h3> SG 135 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>




<!-- PRODUCT 8 -->

        <div class="card" onclick="showPrice(this,'160/160')">

            <img src="C:\Users\jeeva\Downloads\New folder\A4.jpeg">

            <h3> SG 160 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>


<!-- PRODUCT 9 -->

        <div class="card" onclick="showPrice(this,'160/180')">

            <img src="C:\Users\jeeva\Downloads\New folder\A5.jpeg">

            <h3> SG 160 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>



<!-- PRODUCT 10 -->

        <div class="card" onclick="showPrice(this,'180/150')">

            <img src="C:\Users\jeeva\Downloads\New folder\A6.jpeg">

            <h3> SG 180 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>

<!-- PRODUCT 11 -->

        <div class="card" onclick="showPrice(this,'165/180')">

            <img src="C:\Users\jeeva\Downloads\New folder\A7.jpeg">

            <h3> SG 180 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>

<!-- PRODUCT 12 -->

        <div class="card" onclick="showPrice(this,'150/185')">

            <img src="C:\Users\jeeva\Downloads\New folder\A8.jpeg">

            <h3> SG 185 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>

<!-- PRODUCT 13 -->

        <div class="card" onclick="showPrice(this,'165/190')">

            <img src="C:\Users\jeeva\Downloads\New folder\A9.jpeg">

            <h3> SG 190 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>

<!-- PRODUCT 14 -->

        <div class="card" onclick="showPrice(this,'160/185')">

            <img src="C:\Users\jeeva\Downloads\New folder\A10.jpeg">

            <h3> SG 185 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>

<!-- PRODUCT 15 -->

        <div class="card" onclick="showPrice(this,'165/200')">

            <img src="C:\Users\jeeva\Downloads\New folder\A11.jpeg">

            <h3> SG 200 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>

<!-- PRODUCT 16 -->

        <div class="card" onclick="showPrice(this,'210/210')">

            <img src="C:\Users\jeeva\Downloads\New folder\A12.jpeg">

            <h3> SG 210 </h3>

            <p class="details">
                              Click to view details 
            </p>

        </div>


<!-- PRODUCT 1-->

        <div class="card" onclick="showPrice(this,'Kerala style')">

            <img src="C:\Users\jeeva\Downloads\New folder\S1.jpeg">

            <h3> New Solutions </h3>

            <p >
                              Kerala style 
            </p>

        </div>


<!-- PRODUCT 2-->

        <div class="card" onclick="showPrice(this,'Kerala style')">

            <img src="C:\Users\jeeva\Downloads\New folder\S2.jpeg">

            <h3> New Solutions </h3>

            <p >
                              Kerala style 
            </p>

        </div>

<!-- PRODUCT 3-->

        <div class="card" onclick="showPrice(this,'Kerala style')">

            <img src="C:\Users\jeeva\Downloads\New folder\S3.jpeg">

            <h3> New Solutions </h3>

            <p >
                              Kerala style 
            </p>

        </div>



<!-- PRODUCT 4-->

        <div class="card" onclick="showPrice(this,'Kerala style')">

            <img src="C:\Users\jeeva\Downloads\New folder\S4.jpeg">

            <h3> New Solutions </h3>

            <p >
                              Kerala style 
            </p>

        </div>


<!-- PRODUCT 5-->

        <div class="card" onclick="showPrice(this,'Kerala style')">

            <img src="C:\Users\jeeva\Downloads\New folder\S5.jpeg">

            <h3> New Solutions </h3>

            <p >
                              Kerala style 
            </p>

        </div>




<!-- PRODUCT 6-->

        <div class="card" onclick="showPrice(this,'Kerala style')">

            <img src="C:\Users\jeeva\Downloads\New folder\S6.jpeg">

            <h3> New Solutions </h3>

            <p >
                              Kerala style 
            </p>

        </div>
    </div>

</section>












</section>










<!-- SERVICES -->

<section class="section" id="services">

    <h2>Manufacturing & Sales Services</h2>

    <div class="services">

        <div class="service-box">

            <h3>Factory Manufacturing</h3>

            <p>
                High quality steel manufacturing with modern machinery.
            </p>

        </div>

        <div class="service-box">

            <h3>Fast Delivery</h3>

            <p>
                Quick delivery and installation support.
            </p>

        </div>

        <div class="service-box">

            <h3>Customer Support</h3>

            <p>
                24/7 customer support for all services.
            </p>

        </div>

    </div>

</section>




<!-- SINGLE OFFER SECTION -->
<section class="section" id="offer">

    <div class="single-offer">

        <h2>🔥 Special Offer 🔥</h2>

        <h3>All Steel Windows & Doors</h3>

        <p class="offer-text">
            Get Up To
        </p>

        <p class="offer-discount">
            90% OFF
        </p>

        <p class="offer-note">
            Premium Quality Products With Best Price
        </p>

        <a href="https://wa.me/918050547364" target="_blank" class="offer-btn">
            💬 Contact on WhatsApp
        </a>

    </div>

</section>

<!-- CONTACT -->

<section class="section" id="contact">

    <h2>Contact Us</h2>

    <div class="contact-buttons">

        <!-- CALL -->

        <a href="tel:+918050547364">

            📞  CONTACT STEEL GUARD 

        </a>

        <!-- WHATSAPP -->

        <a href="https://wa.me/918050547364" target="_blank">

            💬 WhatsApp

        </a>

        <!-- LOCATION -->

        <a href="https://maps.app.goo.gl/fJNZpwa2Fj4Eru5q7" target="_blank">

            📍 Company Location

        </a>

        <!-- INSTAGRAM -->

        <a href="https://www.instagram.com/steel_guard_doors?utm_source=ig_web_button_share_sheet&igsh=ZDNlZDc0MzIxNw==" target="_blank">

            📸 Instagram

        </a>

        <!-- EMAIL -->

        <a href="mailto:steelguardwindowsanddoors@gmail.com">

            ✉ Company Mail

        </a>

    </div>

</section>









<!-- MODERN COMMENT SECTION -->

<section class="section" id="comment">

<section class="comments">

<h2 class="section-title">Customer Comments</h2>

<div class="comment-form">

<input type="text"
id="cname"
placeholder="Your Name">

<textarea
id="cmessage"
rows="4"
placeholder="Write Your Comment">
</textarea>

<button onclick="sendComment()">
Post Comment
</button>

</div>

<div class="comment-list"
id="commentList">
</div>

</section>

</section>

<script>

function sendComment(){

let name =
document.getElementById("cname").value;

let message =
document.getElementById("cmessage").value;

if(name=="" || message==""){
    alert("Please fill all fields");
    return;
}

let date =
new Date().toLocaleString();

let commentBox =
document.createElement("div");

commentBox.classList.add("comment-box");

commentBox.innerHTML =

'<div class="comment-top">' +

'<div class="profile">' +
name.charAt(0).toUpperCase() +
'</div>' +

'<div>' +
'<h3>' + name + '</h3>' +
'<span>' + date + '</span>' +
'</div>' +

'</div>' +

'<p>' + message + '</p>';

document.getElementById("commentList")
.prepend(commentBox);

document.getElementById("cname").value="";
document.getElementById("cmessage").value="";

}

</script>








<!-- FOOTER -->

<footer>

    <p>
        © 2026 STEEL GUARD WINDOWS and DOORS
    </p>

    <p>
        Premium Manufacturing Company
    </p>

</footer>

<!-- JAVASCRIPT -->

<script>

function showPrice(card, amount){

    let details = card.querySelector(".details");

    details.innerHTML =
    "Size: <span class='price'>" + amount + "</span>";

}

</script>

<script>

let slideIndex = 1;

showSlides(slideIndex);

function plusSlides(n){
    showSlides(slideIndex += n);
}

function showSlides(n){

    let i;

    let slides = document.getElementsByClassName("slides");

    if(n > slides.length){
        slideIndex = 1;
    }

    if(n < 1){
        slideIndex = slides.length;
    }

    for(i = 0; i < slides.length; i++){
        slides[i].style.display = "none";
    }

    slides[slideIndex-1].style.display = "block";
}

/* AUTO SLIDE */

setInterval(function(){
    plusSlides(1);
},3000);

</script>



</body>
</html>
