<template>
  <div>
    <h1>Numero Doble</h1>
    <p>{{ mensaje }}</p>
    <p v-if="doble != 0">Doble {{ doble }}</p>
    <button @click="redirectToHome">Volver a Home</button>
  </div>
</template>

<script>
export default {
  name: "NumeroDoble",
  data() {
    return {
      mensaje: "",
      doble: 0,
    };
  },
  watch: {
    "$route.params.numero"(nextVal, oldVal) {
      if (nextVal != oldVal) {
        this.mensaje = "Esto ha cambiado: " + this.$route.params.numero;
         this.doble =  this.$route.params.numero * 2;
        console.log(nextVal, oldVal);
      }
    },
  },
  mounted() {
    console.log("Param: " + this.$route.params.numero);

    let numero = this.$route.params.numero;

    if (numero == "") {
      this.mensaje = "Sin parametros en la routa";
    } else {
      this.mensaje = "Parametro recibido: " + numero;
    }
  },
  methods: {
    redirectToHome() {
        this.$router.push('/')
    }
  }
};
</script>

<style></style>
