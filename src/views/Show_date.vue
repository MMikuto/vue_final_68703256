<template>
  <h2>แสดงข้อมูลลสินค้า</h2>
  <div class="container mt-4">
    <h2 class="mb-3">รายชื่อสินค้า</h2>
    
    <table class="table table-bordered table-striped">
      <thead class="table-dark">
        <tr>
          <th>รหัสสินค้า</th>  
          <th>ชื่อสินค้า</th>   
          <th>รายละเอียด</th>         
          <th>ราคา</th>     
          <th>จำนวน</th>      
        </tr>
      </thead>

      <tbody>
        <tr v-for="(item,index) in customers" :key="item.customer_id">
          <td>{{ index +1  }}</td>
          <td>{{ item.name}}</td>
          <td>{{ item.description}}</td>
          <td>{{ item.price }}</td> 
          <td>{{ item.num }}</td>
        </tr>
      </tbody>
    </table>


    <div v-if="loading" class="text-center">
      <p>กำลังโหลดข้อมูล...</p>
    </div>

  
    <div v-if="error" class="alert alert-danger">
      {{ error }}
    </div>
  </div>
</template>

<script>
import { ref, onMounted } from "vue";

export default {
  name: "CustomerList", 

  setup() {
    const customers = ref([]); 
    const loading = ref(true); 
    const error = ref(null);   
    const fetchdata = async () => {
      try {
       
        const response = await fetch("http://localhost/vue_final_68703256/php_api/products.php");

      
        if (!response.ok) {
          throw new Error("ไม่สามารถดึงข้อมูลได้");
        }

       
        customers.value = await response.json();

      } catch (err) {
       
        error.value = err.message;

      } finally {
       
        loading.value = false;
      }
    };

    onMounted(() => {
      fetchdata(); 
    });
    
    return {
      customers,
      loading,
      error
    };
  }
};
</script>