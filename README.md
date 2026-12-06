# Kalpak-_demo
author - Kalpak Ghosh
<div id="ask-caterer">
  <style>
    #ask-caterer {
      --maroon: #481723;
      --gold: #D6B36A;
      --cream: #F8F1E7;
      --white: #FFFFFF;
      font-family: Arial, sans-serif;
      color: var(--maroon);
      background: var(--cream);
      width: 100%;
      border-radius: 14px;
      overflow: hidden;
      box-sizing: border-box;
    }

    #ask-caterer * { box-sizing: border-box; }

    #ask-caterer .top {
      background: var(--maroon);
      color: white;
      text-align: center;
      padding: 28px 15px 22px;
      border-bottom: 4px solid var(--gold);
    }

    #ask-caterer .brand {
      font-family: Georgia, serif;
      font-size: clamp(25px, 5vw, 38px);
      font-weight: bold;
      letter-spacing: 2px;
      margin: 0;
    }

    #ask-caterer .tagline {
      color: var(--gold);
      font-size: 13px;
      margin-top: 9px;
      letter-spacing: 1px;
    }

    #ask-caterer .nav {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
      padding: 14px 10px;
      background: #35101A;
    }

    #ask-caterer button,
    #ask-caterer .action {
      cursor: pointer;
      border: 1px solid var(--gold);
      border-radius: 25px;
      padding: 11px 17px;
      font-size: 13px;
      font-weight: bold;
      text-decoration: none;
      display: inline-block;
      transition: .2s;
    }

    #ask-caterer .nav button {
      color: white;
      background: transparent;
    }

    #ask-caterer .nav button.active,
    #ask-caterer .nav button:hover {
      background: var(--gold);
      color: var(--maroon);
    }

    #ask-caterer .content {
      padding: 25px 17px;
      min-height: 320px;
    }

    #ask-caterer .page { display: none; }
    #ask-caterer .page.active { display: block; }

    #ask-caterer h2 {
      font-family: Georgia, serif;
      text-align: center;
      font-size: 27px;
      margin: 8px 0 14px;
      color: var(--maroon);
    }

    #ask-caterer h3 {
      color: var(--maroon);
      font-family: Georgia, serif;
      margin-bottom: 7px;
    }

    #ask-caterer p {
      line-height: 1.65;
      font-size: 15px;
    }

    #ask-caterer .gold-line {
      height: 2px;
      width: 65px;
      background: var(--gold);
      margin: 12px auto 22px;
    }

    #ask-caterer .welcome {
      text-align: center;
      padding: 15px 5px 22px;
    }

    #ask-caterer .welcome .welcome-text {
      max-width: 580px;
      margin: auto;
    }

    #ask-caterer .action {
      background: var(--maroon);
      color: white;
      margin: 7px 4px;
      text-align: center;
    }

    #ask-caterer .action.gold {
      background: var(--gold);
      color: var(--maroon);
    }

    #ask-caterer .menu-card {
      background: white;
      border: 1px solid #ead9b8;
      border-radius: 12px;
      padding: 16px;
      margin: 12px 0;
    }

    #ask-caterer .menu-card h3 {
      margin-top: 0;
    }

    #ask-caterer .note {
      color: #72565A;
      font-size: 13px;
    }

    #ask-caterer .contact-box {
      text-align: center;
      background: white;
      border-radius: 12px;
      padding: 20px 12px;
      border: 1px solid #ead9b8;
    }

    #ask-caterer .footer {
      background: var(--maroon);
      color: white;
      text-align: center;
      padding: 19px 10px;
      font-size: 12px;
    }

    #ask-caterer .footer strong { color: var(--gold); }

    #ask-caterer .center { text-align: center; }

    @media(max-width:480px) {
      #ask-caterer .nav { gap: 6px; }
      #ask-caterer .nav button {
        padding: 9px 12px;
        font-size: 12px;
      }
      #ask-caterer .content { padding: 20px 12px; }
    }
  </style>

  <!-- BRAND HEADER -->
  <header class="top">
    <div class="brand">ASK CATERER</div>
    <div class="tagline">BEYOND CATERING. CREATING EXPERIENCES.</div>
  </header>

  <!-- NAVIGATION BUTTONS -->
  <nav class="nav" aria-label="Smart Menu Navigation">
    <button class="active" data-page="home">HOME</button>
    <button data-page="menu">FOOD MENU</button>
    <button data-page="feedback">FEEDBACK</button>
    <button data-page="reviews">REVIEWS</button>
    <button data-page="contact">CONTACT</button>
    <button data-page="bengali">বাংলা</button>
  </nav>

  <main class="content">

    <!-- HOME -->
    <section class="page active" id="ac-home">
      <div class="welcome">
        <h2>Welcome to the Celebration!</h2>
        <div class="gold-line"></div>
        <div class="welcome-text">
          <p>
            We are delighted to serve you.
            Explore today's menu and enjoy a wonderful
            dining experience with ASK CATERER.
          </p>
          <p><strong>Fresh Food • Quality Service • Memorable Experiences</strong></p>
          <button class="action gold" data-go="menu">
            EXPLORE OUR MENU
          </button>
          <button class="action" data-go="feedback">
            SHARE YOUR FEEDBACK
          </button>
        </div>
      </div>
    </section>

    <!-- FOOD MENU -->
    <section class="page" id="ac-menu">
      <h2>Our Food Menu</h2>
      <div class="gold-line"></div>
      <p class="center">
        Discover the flavours prepared for your celebration.
      </p>

      <div class="menu-card">
        <h3>Welcome Drinks</h3>
        <p>Event menu items will be added here.</p>
      </div>

      <div class="menu-card">
        <h3>Starters</h3>
        <p>Vegetarian and non-vegetarian starters.</p>
      </div>

      <div class="menu-card">
        <h3>Main Course</h3>
        <p>Rice, pulao, breads, vegetables and special dishes.</p>
      </div>

      <div class="menu-card">
        <h3>Non-Vegetarian Specialities</h3>
        <p>Our selected non-vegetarian preparations.</p>
      </div>

      <div class="menu-card">
        <h3>Desserts</h3>
        <p>Delicious sweets and desserts.</p>
      </div>

      <div class="menu-card">
        <h3>Special Menu</h3>
        <p>Special dishes selected for your event.</p>
      </div>

      <p class="note center">
        Note: Actual menu items may vary according to the event.
      </p>
    </section>

    <!-- FEEDBACK -->
    <section class="page" id="ac-feedback">
      <h2>Guest Feedback</h2>
      <div class="gold-line"></div>
      <div class="contact-box">
        <p>
          Your experience matters to us!
          Please share your valuable feedback
          to help us serve you better.
        </p>
        <a class="action gold" data-link="feedback" href="#" target="_blank" rel="noopener">
          GIVE YOUR FEEDBACK
        </a>
        <p class="note">
          Thank you for being part of our celebration.
        </p>
      </div>
    </section>

    <!-- REVIEWS -->
    <section class="page" id="ac-reviews">
      <h2>Share Your Experience</h2>
      <div class="gold-line"></div>
      <div class="contact-box">
        <p>
          Enjoyed the food and service?
          We would love to hear from you.
        </p>
        <a class="action gold" data-link="review" href="#" target="_blank" rel="noopener">
          WRITE A GOOGLE REVIEW
        </a>
      </div>
    </section>

    <!-- CONTACT -->
    <section class="page" id="ac-contact">
      <h2>Contact ASK CATERER</h2>
      <div class="gold-line"></div>
      <div class="contact-box">
        <h3>Let's Make Your Event Special!</h3>
        <p>
          For catering enquiries, event bookings
          and other information, contact us.
        </p>
        <a class="action gold" data-link="whatsapp" href="#" target="_blank" rel="noopener">
          CHAT ON WHATSAPP
        </a>
        <br>
        <a class="action" data-link="instagram" href="#" target="_blank" rel="noopener">
          FOLLOW ON INSTAGRAM
        </a>
      </div>
    </section>

    <!-- BENGALI -->
    <section class="page" id="ac-bengali">
      <h2>ASK CATERER-এ স্বাগতম</h2>
      <div class="gold-line"></div>
      <div class="welcome">
        <p>
          আপনার বিশেষ অনুষ্ঠানে আমাদের পাশে পেয়ে
          আমরা আনন্দিত। আমাদের খাবারের মেনু দেখুন
          এবং আপনার মূল্যবান মতামত জানান।
        </p>
        <p><strong>সুস্বাদু খাবার • উন্নত পরিষেবা • স্মরণীয় অভিজ্ঞতা</strong></p>
        <button class="action gold" data-go="menu">
          খাবারের মেনু দেখুন
        </button>
        <button class="action" data-go="feedback">
          মতামত জানান
        </button>
      </div>
    </section>

  </main>

  <footer class="footer">
    <strong>ASK CATERER</strong><br>
    Beyond Catering. Creating Experiences.<br>
    <span>Thank you for celebrating with us!</span>
  </footer>

  <script>
    (function () {
      const root = document.getElementById("ask-caterer");
      if (!root) return;

      // ADD YOUR REAL LINKS HERE
      const LINKS = {
        feedback: "PASTE_YOUR_GOOGLE_FORM_LINK_HERE",
        review: "PASTE_YOUR_GOOGLE_REVIEW_LINK_HERE",
        whatsapp: "PASTE_YOUR_WHATSAPP_LINK_HERE",
        instagram: "https://www.instagram.com/ask_caterer/"
      };

      function showPage(name) {
        root.querySelectorAll(".page").forEach(function (page) {
          page.classList.remove("active");
        });

        root.querySelectorAll(".nav button").forEach(function (button) {
          button.classList.toggle(
            "active",
            button.dataset.page === name
          );
        });

        const selected = root.querySelector("#ac-" + name);
        if (selected) selected.classList.add("active");
      }

      root.querySelectorAll("[data-page]").forEach(function (button) {
        button.addEventListener("click", function () {
          showPage(button.dataset.page);
        });
      });

      root.querySelectorAll("[data-go]").forEach(function (button) {
        button.addEventListener("click", function () {
          showPage(button.dataset.go);
        });
      });

      root.querySelectorAll("[data-link]").forEach(function (link) {
        const key = link.dataset.link;
        if (LINKS[key] && !LINKS[key].startsWith("PASTE_")) {
          link.href = LINKS[key];
        } else {
          link.addEventListener("click", function (event) {
            event.preventDefault();
            alert("Please add your " + key + " link in the website code first.");
          });
        }
      });
    })();
  </script>
</div>