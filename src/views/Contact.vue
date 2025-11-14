<template>
  <div>
    <Navbar />

    <!-- HERO -->
    <section class="bg-blue-800 text-white py-20 text-center">
      <h1 class="text-5xl font-bold">Contact Pawon</h1>
      <p class="mt-2">Hubungi kami untuk informasi budaya dan sejarah Pawon</p>
    </section>

    <!-- INFO -->
    <section
      class="container mx-auto py-16 px-6 grid grid-cols-1 md:grid-cols-2 gap-12"
    >
      <div>
        <h2 class="text-3xl font-bold text-blue-900 mb-4">Informasi Kontak</h2>
        <p class="text-gray-700 mb-2">Email: FrozenFresh@gmail.com</p>
        <p class="text-gray-700 mb-2">Telepon: +62 819 3456 7881</p>
        <p class="text-gray-700">Alamat: Balikpapan, Kalimantan Timur</p>
      </div>

      <!-- MAP -->
      <div>
        <iframe
          class="w-full h-64 rounded shadow"
          src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3988.8851860302852!2d116.94205287401356!3d-1.2392005987489902!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2df145064fadec09%3A0x78cb0aff97df5366!2sTownhouse%20balicandra!5e0!3m2!1sen!2sid!4v1763089882871!5m2!1sen!2sid" 
        >
        </iframe>
      </div>
    </section>

    <Footer />
  </div>
</template>

<script setup>
import Footer from "../components/Footer.vue";
import Navbar from "../components/Navbar.vue";
</script>
