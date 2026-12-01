<template>
<div>

    <header id="header-box">
        <img src="https://as1.ftcdn.net/v2/jpg/07/23/44/18/1000_F_723441844_VGgC6o4kdqUVfffxo1hqNBZV3yTpdp6I.jpg" alt="Restaurant background">
        <h1> Välkhommen till BUHRGER ONE</h1>
            Da da da da daaaa jag älskar det
    </header>
    

    <main>
        <section id="burgers">
           <h2>Vilken burgare skaru ha?</h2>
             <p>Lägg till de bugarna som ser smarrigast ut! </p> 
             
             <div class="wrapper">
                <Burger v-for="burger in burgers"
                        v-bind:burger="burger" 
                        v-bind:key="burger.name"
                        v-on:orderedBurger="addToOrder($event)"/>
            </div>    
        </section>


        <section id="contact">
          <h2>Kundinformation</h2>
          <p>Alltså vi måste ju veta var vi kan leeeverera den saftiga buragren någonstans</p>
          <form>
            <p>
              <label for="fullname">Full name</label><br>
              <input type="text" id="fullname" v-model="fullName" placeholder="First- and Last name" required>
            </p>
            <p>
              <label for="email">E-mail</label><br>
              <input type="email" id="email" v-model="email" placeholder="E-mail address" required>
            </p>

            <p>
              <label for="paymentmethod">Payment method</label><br>
              <select id="paymentmethod" v-model="paymentMethod">
                <option>Card</option>
                <option>Swish</option>
                <option>Sms lån</option>
                <option>Klarna</option>
                <option>Faktura</option>
              </select>
            </p>
            <p>
              <label>Gender</label><br>
              <input type="radio" id="male" v-model="gender" value="male">
              <label for="male">Male</label><br>

              <input type="radio" id="female" v-model="gender" value="female">
              <label for="female">Female</label><br>

              <input type="radio" id="undisclosed" v-model="gender" value="undisclosed">
              <label for="undisclosed">Do not wish to provide</label>
            </p>
          </form>
          <p>Välj leveransplats genom att klicka på kartan:</p>
              <div id="map-container">
                <div id="map" v-on:click="setLocation">
                  <div v-bind:style="{ left: location.x + 'px', top: location.y + 'px' }">T
                  </div>
                </div>
              </div>
        </section>

        <button type="button" v-on:click="placeOrder">
          <img src="https://thumbs.dreamstime.com/b/knappen-best%C3%A4ller-nu-107614469.jpg" alt="Send icon" width="500">
        </button>

    </main>
     <footer>
        <h3>Öppetider:</h3>
        <p>Måndag
            11:00 - 20:00<br />
            Tisdag
            11:00 - 20:00<br />
            Onsdag
            11:00 - 20:00<br />
            Torsdag
            11:00 - 20:00<br />
            Fredag
            11:00 - 21:00<br /> 
            Lördag
            12:00 - 20:00<br /> 
            Söndag
            12:00 - 20:00
        </p>
        
        <h3>Kontakta oss</h3>
        <p>Vi vill helst inte höra från dig! Kontakta oss via e-post eller inte alls 
        <br />
          buhrger.one@fetahamburgare.org
        </p>
     </footer>

</div>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");

function MenuItem(name, kCal, url, lactose, gluten) {
  this.name = name;
  this.kCal = kCal;
  this.url = url;
  this.lactose = lactose;
  this.gluten = gluten;
}


export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: menu,
      fullName: '',
      email: '',
      paymentMethod: 'Card',
      gender: 'undisclosed',
      orderedBurgers: {},
      location: {x: 0, y: 0}
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    setLocation: function (event) {
      var offset = {
        x: event.currentTarget.getBoundingClientRect().left,
        y: event.currentTarget.getBoundingClientRect().top
      };
      this.location.x = event.clientX - 10 - offset.x;
      this.location.y = event.clientY - 10 - offset.y;
    },
    placeOrder: function () {
      console.log(
        this.fullName,
        this.email,
        this.paymentMethod,
        this.gender,
        this.orderedBurgers
      );
      socket.emit("addOrder", {
        orderId: this.getOrderNumber(),
        details: {
          x: this.location.x,
          y: this.location.y,
          fullName: this.fullName,
          email: this.email,
          paymentMethod: this.paymentMethod,
          gender: this.gender
        },
        orderItems: this.orderedBurgers
      });
    },
    addToOrder: function (event) {
      this.orderedBurgers[event.name] = event.amount;
    }
  }
}
</script>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');

body {
  font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
  font-size: 1.1em;
}

.ingredient {
  font-weight: bold;
}

section {
  margin: 20px;
  padding: 20px;
}

#burgers {
  background-color: black;
  color: white;
  border: 6px dashed white;
}

#contact {
  border: 2px dashed black;
}

button {
  margin: 30px;
  padding: 1px 1px;
}

button:hover {
  background-color: #d4edda;
  cursor: pointer;
}

#header-box {
  position: relative;
  margin: 20px;
  height: 200px;
  overflow: hidden;
}

#header-box img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 30%;
  opacity: 0.5;
}

#header-box h1 {
  position: absolute;
  top: 50px;
  left: 40px;
  margin: 0;
}

.wrapper {
  display: grid;
  grid-gap: 20px;
  grid-template-columns: 1fr 1fr 1fr;
}

.burger-item {
  padding: 20px;
}

.burger-item img {
  width: 220px;
  height: 180px;
  object-fit: cover;
}
#map-container {
  width: 100%;
  height: 400px;
  overflow: scroll;
  border: 1px solid black;
}

#map {
  position: relative;
  width: 1920px;
  height: 1078px;
  background: url("/img/polacks.jpg");
}

#map div {
  position: absolute;
  background: black;
  color: white;
  border-radius: 10px;
  width: 20px;
  height: 20px;
  text-align: center;
}
</style>
