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
            v-model="firstname"
            placeholder="กรอกชื่อสินค้า"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label">รายละเอียด</label>
          <input 
            type="text" 
            class="form-control" 
            v-model="lastname"
            placeholder="กรอกนามสกุล"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label">เบอร์โทร</label>
          <input 
            type="tel" 
            class="form-control" 
            v-model="phone"
            placeholder="กรอกเบอร์โทร"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label">Email</label>
          <input 
            type="email" 
            class="form-control" 
            v-model="email"
            placeholder="Enter email"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label">Faculty</label>
          <input 
            type="text" 
            class="form-control" 
            v-model="faculty"
            placeholder="กรอกคณะ"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label">Password</label>
          <input 
            type="password" 
            class="form-control" 
            v-model="password"
            placeholder="Enter password"
            required
          >
        </div>

        <button type="submit" class="btn btn-success w-100">
          สมัครสมาชิก
        </button>

      </form>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      firstname: '',
      lastname: '',
      phone: '',
      email: '',
      faculty: '',
      password: ''
    }
  },
  methods: {
    handleRegister() {
      if (
        !this.firstname ||
        !this.lastname ||
        !this.phone ||
        !this.email ||
        !this.faculty ||
        !this.password
      ) {
        alert('กรุณากรอกข้อมูลให้ครบ')
        return
      }

      console.log({
        firstname: this.firstname,
        lastname: this.lastname,
        phone: this.phone,
        email: this.email,
        faculty: this.faculty,
        password: this.password
      })

      // Send data to PHP API
      fetch('http://localhost/project_student_68703256/php.api/register_student.php', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          firstname: this.firstname,
          lastname: this.lastname,
          phone: this.phone,
          email: this.email,
          faculty: this.faculty
        })
      })
      .then(response => response.json())
      .then(result => {
        if (result.status === 'success') {
          alert('สมัครสมาชิกสำเร็จ')
          // Reset form
          this.firstname = ''
          this.lastname = ''
          this.phone = ''
          this.email = ''
          this.faculty = ''
          this.password = ''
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