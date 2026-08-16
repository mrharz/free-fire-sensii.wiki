Welcome to the free-fire-sensii wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>FREE FIRE SENSI</title>

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            min-height: 100vh;
            font-family: Arial, Helvetica, sans-serif;
            color: #ffffff;

            background:
                linear-gradient(
                    rgba(0, 0, 0, 0.68),
                    rgba(0, 0, 0, 0.68)
                ),
                url("freefire-bg.png");

            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            background-attachment: fixed;
        }

        .container {
            width: 94%;
            max-width: 650px;
            margin: auto;
            padding: 35px 0 50px;
        }

        /* HEADER */

        header {
            text-align: center;
            margin-bottom: 25px;
        }

        .logo {
            width: 130px;
            height: 130px;
            object-fit: contain;
            margin-bottom: 10px;

            filter:
                drop-shadow(0 0 15px rgba(255, 0, 0, 0.4));
        }

        .main-title {
            font-size: clamp(32px, 8vw, 52px);
            font-weight: 900;
            letter-spacing: 2px;
            text-shadow: 0 4px 15px #000;
        }

        .subtitle {
            margin-top: 8px;
            color: #cccccc;
            font-size: 15px;
        }

        /* MAIN CARD */

        .card {
            background: rgba(10, 10, 10, 0.90);
            border: 1px solid rgba(255, 255, 255, 0.12);
            border-radius: 18px;
            padding: 25px;

            box-shadow:
                0 20px 50px rgba(0, 0, 0, 0.6);

            backdrop-filter: blur(7px);
        }

        /* FORM */

        .form-group {
            margin-bottom: 18px;
        }

        label {
            display: block;
            margin-bottom: 8px;

            font-size: 14px;
            font-weight: 700;
            letter-spacing: 0.5px;
        }

        select,
        input {
            width: 100%;
            padding: 14px 15px;

            background: #111111;
            color: #ffffff;

            border: 1px solid #3a3a3a;
            border-radius: 10px;

            font-size: 15px;
            outline: none;
        }

        select:focus,
        input:focus {
            border-color: #ff2020;
        }

        input {
            margin-bottom: 0;
        }

        /* BUTTON */

        .btn {
            width: 100%;
            padding: 15px;

            border: none;
            border-radius: 10px;

            background: #ff2020;
            color: #ffffff;

            font-size: 16px;
            font-weight: 900;

            cursor: pointer;

            transition: 0.2s;
        }

        .btn:hover {
            background: #d91414;
            transform: translateY(-1px);
        }

        /* RESULT */

        #result {
            display: none;
            margin-top: 20px;
        }

        .phone-name {
            text-align: center;
            margin-bottom: 20px;

            font-size: 23px;
            font-weight: 800;
        }

        .sensi-row {
            display: flex;
            justify-content: space-between;
            align-items: center;

            padding: 15px 4px;

            border-bottom: 1px solid #2c2c2c;
        }

        .sensi-row:last-of-type {
            border-bottom: none;
        }

        .sensi-value {
            color: #ff3030;
            font-size: 20px;
            font-weight: 900;
        }

        /* COPY BUTTON */

        .copy-btn {
            margin-top: 20px;

            background: #202020;
            border: 1px solid #444444;
        }

        .copy-btn:hover {
            background: #303030;
        }

        /* INFO */

        .info {
            margin-top: 16px;

            color: #999999;

            font-size: 12px;
            line-height: 1.5;
            text-align: center;
        }

        /* FOOTER */

        footer {
            text-align: center;

            margin-top: 22px;

            color: #888888;

            font-size: 12px;
        }

        /* MOBILE */

        @media (max-width: 480px) {

            .container {
                width: 92%;
                padding-top: 25px;
            }

            .card {
                padding: 18px;
            }

            .logo {
                width: 105px;
                height: 105px;
            }

            .main-title {
                font-size: 32px;
            }

        }
    </style>
</head>


<body>

<div class="container">

    <!-- HEADER -->

    <header>

        <!--
            Your uploaded Free Fire image.
            Keep freefire-bg.png in the same folder.
        -->

        <img
            src="freefire-bg.png"
            alt="Free Fire"
            class="logo"
        >

        <h1 class="main-title">
            FREE FIRE SENSI
        </h1>

        <p class="subtitle">
            Find the recommended sensitivity for your phone
        </p>

    </header>


    <!-- MAIN -->

    <div class="card">

        <!-- BRAND -->

        <div class="form-group">

            <label for="brand">
                PHONE BRAND
            </label>

            <select
                id="brand"
                onchange="loadPhones()"
            >

                <option value="">
                    Select Phone Brand
                </option>

                <option value="samsung">
                    Samsung
                </option>

                <option value="iphone">
                    iPhone
                </option>

                <option value="tecno">
                    Tecno
                </option>

                <option value="infinix">
                    Infinix
                </option>

                <option value="redmi">
                    Redmi
                </option>

                <option value="vivo">
                    Vivo
                </option>

                <option value="pixel">
                    Google Pixel
                </option>

            </select>

        </div>


        <!-- SEARCH -->

        <div class="form-group">

            <label for="phoneSearch">
                SEARCH PHONE
            </label>

            <input
                type="text"
                id="phoneSearch"
                placeholder="Example: S23, A20, iPhone 13..."
                oninput="filterPhones()"
            >

        </div>


        <!-- PHONE -->

        <div class="form-group">

            <label for="phone">
                PHONE MODEL
            </label>

            <select id="phone">

                <option value="">
                    Select Phone
                </option>

            </select>

        </div>


        <!-- GET SENSI -->

        <button
            class="btn"
            onclick="getSensi()"
        >
            GET SENSI
        </button>


        <!-- RESULT -->

        <div id="result">

            <h2
                class="phone-name"
                id="phoneName"
            ></h2>


            <div class="sensi-row">

                <span>
                    General
                </span>

                <span
                    class="sensi-value"
                    id="general"
                ></span>

            </div>


            <div class="sensi-row">

                <span>
                    Red Dot
                </span>

                <span
                    class="sensi-value"
                    id="redDot"
                ></span>

            </div>


            <div class="sensi-row">

                <span>
                    2x Scope
                </span>

                <span
                    class="sensi-value"
                    id="scope2x"
                ></span>

            </div>


            <div class="sensi-row">

                <span>
                    4x Scope
                </span>

                <span
                    class="sensi-value"
                    id="scope4x"
                ></span>

            </div>


            <div class="sensi-row">

                <span>
                    Sniper Scope
                </span>

                <span
                    class="sensi-value"
                    id="sniper"
                ></span>

            </div>


            <div class="sensi-row">

                <span>
                    Free Look
                </span>

                <span
                    class="sensi-value"
                    id="freeLook"
                ></span>

            </div>


            <!-- COPY -->

            <button
                class="btn copy-btn"
                onclick="copySensi()"
            >
                COPY SENSI
            </button>


            <p class="info">
                These are recommended starting values.
                Actual performance can vary depending on
                FPS, touch response, device settings and
                individual play style.
            </p>

        </div>

    </div>


    <footer>
        FREE FIRE SENSI
    </footer>

</div>


<script>

/* ==========================================
   PHONE DATABASE
========================================== */

const phones = {

    /* ==============================
       SAMSUNG
    ============================== */

    samsung: {

        "Samsung Galaxy S":
            [85, 80, 75, 70, 45, 70],

        "Samsung Galaxy S2":
            [88, 83, 78, 73, 47, 73],

        "Samsung Galaxy S3":
            [90, 85, 80, 75, 48, 75],

        "Samsung Galaxy S4":
            [92, 87, 82, 77, 50, 77],

        "Samsung Galaxy S5":
            [94, 89, 84, 79, 52, 79],

        "Samsung Galaxy S6":
            [95, 90, 85, 80, 52, 80],

        "Samsung Galaxy S7":
            [96, 91, 86, 81, 53, 81],

        "Samsung Galaxy S8":
            [97, 92, 87, 82, 54, 82],

        "Samsung Galaxy S9":
            [98, 93, 88, 83, 55, 83],

        "Samsung Galaxy S10":
            [99, 94, 89, 84, 55, 85],

        "Samsung Galaxy S20":
            [100, 95, 90, 85, 56, 87],

        "Samsung Galaxy S21":
            [100, 96, 91, 86, 57, 88],

        "Samsung Galaxy S22":
            [100, 97, 92, 87, 58, 89],

        "Samsung Galaxy S23":
            [100, 97, 93, 88, 59, 90],

        "Samsung Galaxy S24":
            [100, 98, 94, 89, 60, 91],

        "Samsung Galaxy S25":
            [100, 98, 95, 90, 61, 92],

        "Samsung Galaxy S26":
            [100, 99, 96, 91, 62, 93]
    },


    /* ==============================
       IPHONE
    ============================== */

    iphone: {

        "iPhone 11":
            [100, 96, 91, 86, 57, 90],

        "iPhone 12":
            [100, 97, 92, 87, 58, 91],

        "iPhone 13":
            [100, 98, 93, 88, 60, 92],

        "iPhone 14":
            [100, 98, 94, 89, 61, 93],

        "iPhone 15":
            [100, 99, 95, 90, 62, 94],

        "iPhone 16":
            [100, 99, 96, 91, 63, 95],

        "iPhone 17":
            [100, 100, 97, 92, 64, 96]
    },


    /* ==============================
       TECNO
    ============================== */

    tecno: {

        "Tecno Spark 10":
            [96, 92, 87, 82, 52, 84],

        "Tecno Spark 20":
            [98, 94, 89, 84, 54, 86],

        "Tecno Camon 20":
            [99, 95, 90, 85, 55, 88],

        "Tecno Camon 30":
            [100, 96, 91, 86, 57, 90],

        "Tecno Pova 5":
            [100, 97, 92, 87, 58, 91]
    },


    /* ==============================
       INFINIX
    ============================== */

    infinix: {

        "Infinix Hot 20":
            [96, 92, 87, 82, 52, 84],

        "Infinix Hot 30":
            [98, 94, 89, 84, 54, 86],

        "Infinix Hot 40":
            [99, 95, 90, 85, 56, 88],

        "Infinix Note 30":
            [99, 96, 91, 86, 57, 90],

        "Infinix GT 10 Pro":
            [100, 98, 94, 89, 60, 93]
    },


    /* ==============================
       REDMI
    ============================== */

    redmi: {

        "Redmi 9":
            [94, 90, 85, 80, 50, 80],

        "Redmi 10":
            [96, 92, 87, 82, 52, 83],

        "Redmi 12":
            [98, 94, 89, 84, 54, 86],

        "Redmi Note 10":
            [97, 93, 88, 83, 53, 85],

        "Redmi Note 11":
            [98, 94, 89, 84, 54, 87],

        "Redmi Note 12":
            [100, 96, 91, 86, 57, 90]
    },


    /* ==============================
       VIVO
    ============================== */

    vivo: {

        "Vivo Y20":
            [95, 91, 86, 81, 51, 82],

        "Vivo Y21":
            [97, 93, 88, 83, 53, 85],

        "Vivo Y22":
            [98, 94, 89, 84, 54, 87],

        "Vivo V23":
            [99, 96, 91, 86, 57, 90],

        "Vivo V25":
            [100, 97, 92, 87, 58, 92]
    },


    /* ==============================
       GOOGLE PIXEL
    ============================== */

    pixel: {

        "Google Pixel 6":
            [98, 94, 89, 84, 55, 87],

        "Google Pixel 7":
            [99, 95, 90, 85, 57, 89],

        "Google Pixel 8":
            [100, 97, 92, 87, 59, 91],

        "Google Pixel 9":
            [100, 98, 94, 89, 61, 93],

        "Google Pixel 10":
            [100, 99, 95, 90, 63, 95]
    }

};


/* ==========================================
   CURRENT PHONE LIST
========================================== */

let currentPhones = {};


/* ==========================================
   LOAD PHONES
========================================== */

function loadPhones() {

    const brand =
        document.getElementById("brand").value;

    const phoneSelect =
        document.getElementById("phone");

    const search =
        document.getElementById("phoneSearch");


    phoneSelect.innerHTML =
        '<option value="">Select Phone</option>';

    search.value = "";

    currentPhones = {};


    if (!brand) {

        return;

    }


    currentPhones = phones[brand];


    Object.keys(currentPhones).forEach(
        function(phone) {

            addPhoneOption(phone);

        }
    );

}


/* ==========================================
   ADD PHONE OPTION
========================================== */

function addPhoneOption(phone) {

    const option =
        document.createElement("option");

    option.value = phone;

    option.textContent = phone;

    document
        .getElementById("phone")
        .appendChild(option);

}


/* ==========================================
   SEARCH PHONE
========================================== */

function filterPhones() {

    const search =
        document
        .getElementById("phoneSearch")
        .value
        .toLowerCase()
        .trim();


    const phoneSelect =
        document.getElementById("phone");


    phoneSelect.innerHTML =
        '<option value="">Select Phone</option>';


    if (
        Object.keys(currentPhones).length === 0
    ) {

        return;

    }


    Object.keys(currentPhones)

        .filter(function(phone) {

            return phone
                .toLowerCase()
                .includes(search);

        })

        .forEach(function(phone) {

            addPhoneOption(phone);

        });

}


/* ==========================================
   GET SENSI
========================================== */

function getSensi() {

    const brand =
        document.getElementById("brand").value;

    const phone =
        document.getElementById("phone").value;


    if (!brand || !phone) {

        alert(
            "Please select your phone brand and phone model."
        );

        return;

    }


    const data =
        phones[brand][phone];


    document
        .getElementById("phoneName")
        .textContent = phone;


    document
        .getElementById("general")
        .textContent = data[0];


    document
        .getElementById("redDot")
        .textContent = data[1];


    document
        .getElementById("scope2x")
        .textContent = data[2];


    document
        .getElementById("scope4x")
        .textContent = data[3];


    document
        .getElementById("sniper")
        .textContent = data[4];


    document
        .getElementById("freeLook")
        .textContent = data[5];


    document
        .getElementById("result")
        .style.display = "block";

}


/* ==========================================
   COPY SENSI
========================================== */

function copySensi() {

    const phone =
        document
        .getElementById("phoneName")
        .textContent;


    const general =
        document
        .getElementById("general")
        .textContent;


    const redDot =
        document
        .getElementById("redDot")
        .textContent;


    const scope2x =
        document
        .getElementById("scope2x")
        .textContent;


    const scope4x =
        document
        .getElementById("scope4x")
        .textContent;


    const sniper =
        document
        .getElementById("sniper")
        .textContent;


    const freeLook =
        document
        .getElementById("freeLook")
        .textContent;


    const text =

`FREE FIRE SENSI

Phone: ${phone}

General: ${general}
Red Dot: ${redDot}
2x Scope: ${scope2x}
4x Scope: ${scope4x}
Sniper Scope: ${sniper}
Free Look: ${freeLook}`;


    navigator
        .clipboard
        .writeText(text)

        .then(function() {

            alert("Sensi copied!");

        })

        .catch(function() {

            alert(
                "Unable to copy automatically."
            );

        });

}

</script>

</body>
</html>