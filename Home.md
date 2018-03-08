Welcome to the mobile-coffee-app wiki!

## Get the lat and lng of a marker

What you need:
+ Have [vue2-google-maps](https://www.npmjs.com/package/vue2-google-maps) installed
+ An API key to google map 

**apikey.js** (a safe place to store your api key -> add the file to your gitignore)
```js
export function apikey() {
  return 'pasteYourAPIkeyHere';
}
```

**main.js**
```js
import Vue from 'vue'
import App from './App.vue'
import {apikey} from './apikey.js'
import * as VueGoogleMaps from 'vue2-google-maps'

let myApiKey = apikey();

Vue.use(VueGoogleMaps, {
  load: {
    key: myApiKey,
  }
});

new Vue({
  el: '#app',
  render: h => h(App)
})
```
**App.vue** minimal version
```vue
<template>
  <div id="app">
    <h1>{{ msg }}</h1>
    <p>lattitude: {{ markerlat }}</p>
    <p>longitude: {{ markerlng }}</p>
    <gmap-map
    class="map-google"
      :center="{lat:10.0, lng:10.0}"
      :zoom="2"
      style="width: 100%; height: 800px"
    >
      <gmap-marker
          :key="0"
          :position="getCoords"
          :clickable="true"
          :draggable="true"
          @dragend="getMarkerPosition($event.latLng)"
        ></gmap-marker>
    </gmap-map>
  </div>
</template>

<script>
export default {
  name: 'app',
  data () {
    return {
      msg: 'Get marker coords',
      markerlat: 10,
      markerlng: 10
    }
  },
  methods: {
    getMarkerPosition(dt) {
      console.log(`lattitude: ${dt.lat()} | longitude: ${dt.lng()}`);
      this.markerlat = dt.lat();
      this.markerlng = dt.lng();
  },
  computed: {
    getCoords() {
      return  { lat: this.markerlat, lng: this.markerlng };
    }
  }
 }
}
</script>
```
**App.vue**
```vue
<template>
  <div id="app">
    <img src="./assets/logo.png">
    <h1>{{ msg }}</h1>
    <p>lattitude: {{ markerlat }}</p>
    <p>longitude: {{ markerlng }}</p>

    <form @submit="sub" action="#" method="post">
          <div class="form-item">
            <label for="lattitude">lattitude</label>
            <input id="lattitude" v-model="markerlat" :placeholder="markerlat">
          </div>
          <div class="form-item">
            <label for="longitude">longitude</label>
            <input id="longitude" v-model="markerlng" :placeholder="markerlng">
          </div>
          <button type="submit">Add</button>
    </form>

    <gmap-map
    class="map-google"
      :center="{lat:10.0, lng:10.0}"
      :zoom="2"
      style="width: 100%; height: 800px"
    >
      <gmap-marker
          :key="0"
          :position="getCoords"
          :clickable="true"
          :draggable="true"
          @dragend="getMarkerPosition($event.latLng)"
        ></gmap-marker>
    </gmap-map>
  </div>
</template>

<script>
export default {
  name: 'app',
  data () {
    return {
      msg: 'Get marker coords',
      markerlat: 10,
      markerlng: 10
    }
  },
  methods: {
    getMarkerPosition(dt) {
      console.log(`lattitude: ${dt.lat()} | longitude: ${dt.lng()}`);
      this.markerlat = dt.lat();
      this.markerlng = dt.lng();
    },
    sub(event) {
      event.preventDefault();
      console.log(`You will send -> lattitude: ${this.markerlat} | longitude: ${this.markerlng}`);
    }
  },
  computed: {
    getCoords() {
      return  { lat: this.markerlat, lng: this.markerlng };
    }
  }

}
</script>

<style lang="scss">
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
  margin: auto;
  max-width: 800px;
}

h1, h2 {
  font-weight: normal;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  display: inline-block;
  margin: 0 10px;
}

a {
  color: #42b983;
}

form {
  margin: 20px;
}

.form-item {
  margin: 10px;
}
</style>
```