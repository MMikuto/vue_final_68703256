<template>
  <div class="d-flex justify-content-center align-items-center vh-100">
    <div class="card shadow p-4" style="width: 400px; border-radius: 15px;">
      <h3 class="text-center mb-4">เพิ่มข้อมูลสินค้า</h3>

      <form @submit.prevent="handleRegister">
        
        <div class="mb-3">
          <label class="form-label">ชื่่อสินค้า</label>
          <input 
            type="text" 
            class="form-control" 
            v-model="name"
            placeholder="กรอกชื่อสินค้า"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label">รายละเอียด</label>
          <input 
            type="text" 
            class="form-control" 
            v-model="description"
            placeholder="รายละเอียด"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label">ราคา</label>
          <input 
            type="tel" 
            class="form-control" 
            v-model="price"
            placeholder="ราคา"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label">จำนวน</label>
          <input 
            type="Number" 
            class="form-control" 
            v-model="num"
            placeholder="จำนวน"
            required
          >
        </div>

        <button type="submit" class="btn btn-success w-100">
          เพิ่มสินค้า
        </button>

      </form>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      id: '',
      name: '',
      price: '',
      description: '',
      num: '',
    }
  },
  methods: {
    handleRegister() {
      if (
        
        !this.name ||
        !this.price ||
        !this.description ||
        !this.num

      ) {
        alert('กรุณากรอกข้อมูลให้ครบ')
        return
      }

      console.log({
        id: this.id,
        name: this.name,
        price: this.price,
        description: this.description,
        num: this.num,
      })

      // Send data to PHP API
      fetch('http://localhost/vue_final_68703256/php_api/add_product.php', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          id: this.id,
          name: this.name,
          price: this.price,
          description: this.description,
          num: this.num
        })
      })
      .then(response => response.json())
      .then(result => {
        if (result.status === 'success') {
          alert('สมัครสมาชิกสำเร็จ')
          // Reset form
          this.id = ''
          this.name = ''
          this.price = ''
          this.description = ''
          this.num = ''
        } else {
          alert(result.message)
        }
      })
      .catch(err => {
        alert('Error: ' + err.message)
      })
    }
  }
}
</script>

<style>
</style>