<script>
import Listaz from './components/Listaz.vue';
import UjGyakorlat from './components/UjGyakorlat.vue';

export default {
  components: {
    Listaz,
    UjGyakorlat
  },
  data() {
    return {
      edzesek: []
    }
  },
  methods: {
    rogzit(edzes) {
      fetch(`http://127.0.0.1:8000/api/edzesnaplo`, {
        method: "POST",
        body: JSON.stringify(edzes),
        headers: {
          'Content-Type': 'application/json',
          'Accept': 'application/json'
        }
      })
      .then(leker())
    },
    leker() {
      fetch(`http://127.0.0.1:8000/api/edzesnaplo`, {method: "GET"})
      .then(response=>response.json())
      .then(data => {
        let adatok = data.data
        adatok.forEach(edzes => {
          this.edzesek.push(edzes);
        });
        
      })
    }
  },
  mounted() {
    this.leker()
  }
}
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col-md-6">
        <UjGyakorlat @transferData="rogzit"/>
      </div>
      <div class="col-md-6">
        <Listaz :edzesek="edzesek"/>
      </div>
    </div>
  </div>
</template>

<style>
  body{
    background-image: url(./images/Kép.png);
  }
</style>