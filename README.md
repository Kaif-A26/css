* {
    margin: 0;
    padding: 0;
}

@font-face {
    font-family: "Dongle-light";
    src: url("Dongle/Dongle-Light.ttf");
}

@font-face {
    font-family: "Dongle-Regular";
    src: url("Dongle/Dongle-Regular.ttf");
}

@font-face {
    font-family: "Dongle-bold";
    src: url("Dongle/Dongle-Bold.ttf");
}

header {
    display: flex;
    padding: 20px;
    background-color: #fff;
    padding: 10px 20px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    align-items: center;
}

header .logo {
    font-family: "Dongle-bold";
    font-size: 30px;
    color: #07090a;
    margin-left: 20px;
}

.logo img {
    max-width: 15%;
}

.nav-menu ul {
    display: flex;
}

.nav-menu li {
    list-style: none;
    margin: 20px;
}

.nav-menu li:last-child {
    margin-right: 0;
}

.nav-menu a {
    text-decoration: none;
    font-family: "Dongle-bold";
    font-size: 1.6rem;
    color: #333;
    transition: all ease 0.3s;
}

.nav-menu a:hover {
    color: #ff7f50;
}

.hero {
    position: relative;
    height: 600px;
    overflow: hidden;
}

.hero-image img {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    z-index: -1;
}

.hero-content {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    color: #fff;
    text-align: center;
}

.hero-content h1 {
    font-family: "Dongle-bold";
    font-size: 4rem;
}

.hero-content p {
    font-family: "Dongle-regular";
    font-size: 1.8rem;
    margin-top: -20px;
    margin-bottom: 10px;
}

.hero-botton {
    display: inline-block;
    text-decoration: none;
    color: #fff;
    background-color: #094ad6;
    padding: 12px 30px;
    border-radius: 50px;
    font-family: "Dongle-light";
    font-size: 1.6rem;
    transition: all ease 0.3s;
}

.hero-botton:hover {
    background-color: #333;
}

.destinations {
    font-size: 2.4rem;
    font-family: "Dongle-bold";
    margin: 40px 80px;
    text-align: center;

}

destinations h2 {
    margin-bottom: 40px;
}

.destination-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;

}

.destination-item img {
    width: 100%;
    height: 400px;
    object-fit: cover;
}

.hero-botton {
    display: block;
    filter: drop-shadow(0 0 10px);
    color: #e0470a;
}

.destination-item {
    text-align: left;
}

.destination-item h3 {
    font-family: "Dongle-bold";
    font-size: 1.8rem;
    margin-top: 10px;
}

.destination-item p {
    font-family: "Dongle-light";
    font-size: 1.4rem;
    margin-top: 5px;
}
