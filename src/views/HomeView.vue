<template>
<div>

    <header id="header-box">
        <img src="https://blogg.guestro.se/wp-content/uploads/2022/06/hamburgeriet-vasterasguestro-2022-1024x383.jpg" alt="Restaurant background">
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
          <p>Alltså vi måste ju veta var vi kan leeverera den saftiga buragren någonstans</p>
          <form>
            <p>
              <label for="fullname">Full name</label><br>
              <input type="text" id="fullname" v-model="fullName" placeholder="First- and Last name" required>
              {{ fullName }}
            </p>
            <p>
              <label for="email">E-mail</label><br>
              <input type="email" id="email" v-model="email" placeholder="E-mail address" required>
            </p>
            <p>
              <label for="street">Street</label><br>
              <input type="text" id="street" v-model="street" placeholder="Street name" required>
            </p>
            <p>
              <label for="housenumber">House number</label><br>
              <input type="number" id="housenumber" v-model="houseNumber" placeholder="House number">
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
        </section>

        <button type="button" v-on:click="placeOrder">
          <img src="https://cdn3d.iconscout.com/3d/premium/thumb/submit-button-3d-icon-png-download-11222826.png" alt="Send icon" width="100">
        </button>

    </main>
     <footer>
        <hr>
        Konakt info ksk
        <br />
        <span>This is an in-line element</span>
        <br />
        <a href="http://www.google.com/">This is an in-line element</a><br />
        <img src="http://www.irisa.fr/celtique/genet/span/span.gif" alt="Span" title="Another in-line element" style="width: 200px">
        <br />
     </footer>
    <div id="map" v-on:click="addOrder">
    click here
    </div>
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
      street: '',
      houseNumber: '',
      paymentMethod: 'Card',
      gender: 'undisclosed',
      orderedBurgers: {}
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addOrder: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: event.clientX - 10 - offset.x,
                                           y: event.clientY - 10 - offset.y },
                                orderItems: ["Beans", "Curry"]
                              }
                 );
    },
    placeOrder: function () {
      console.log(
        this.fullName,
        this.email,
        this.street,
        this.houseNumber,
        this.paymentMethod,
        this.gender,
        this.orderedBurgers
      );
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
  font-size: 1.0em;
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
  border: 2px dashed white;
}

#contact {
  border: 2px dashed black;
}

button {
  margin: 20px;
  padding: 10px 15px;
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
  height: auto;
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
  #map {
    width: 300px;
    height: 300px;
    background-color: red;
  }
</style>