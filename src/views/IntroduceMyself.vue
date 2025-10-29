<template>
  <div>
    <div class="position-relative">
      <div class="position-relative" width="100%">
        <v-row>
          <v-col cols="12" class="pa-0">
            <v-img height="300px" position="top" src="../assets/bg.svg"></v-img>
          </v-col>
          <v-col cols="12" class="pa-0" style="height: 300px"></v-col>
        </v-row>
        <v-row class="row2">
          <v-col cols="6">
            <div class="sec1">
              <v-card class="ali" width="350px">
                <v-img
                  cover
                  src="../assets/user.jpg"
                ></v-img>
              </v-card>
            </div>
          </v-col>
          <v-col cols="6">
            <div class="sec2">
              <div class="text1">
                <h1>นางสาว ชัญญา โทมี</h1>
                <h2>ชื่อเล่น ปาล์ม</h2>
              </div>
              <div class="sectext2" >
                <div class="text2">
                  <h3>
                    จบจาก มหาวิทยาลัยขอนแก่น<br />คณะวิทยาลัยการคอมพิวเตอร์<br />สาขาเทคโนโลยีสารสนเทศ
                  </h3>
                </div>
                <div class="img" >
                  <v-img height="220px" width="200px" src="../assets/spongbob.png"></v-img>
                </div>
              </div>
            </div>
          </v-col>
        </v-row>
      </div>
      <div class="cards">
        <v-row>
          <v-col cols="4" v-for="(item, index) in items" :key="index">
            <v-card class="mx-auto" max-width="344">
              <v-img :src="item.imglink" height="200px"></v-img>
              <v-card-title>{{ item.titlemessage }}</v-card-title>
              <v-card-subtitle>{{ item.message }}</v-card-subtitle>

              <v-card-actions>
                <v-spacer></v-spacer>
                <v-btn icon @click="toggleCard(index)">
                  <v-icon>{{
                    show === index ? "mdi-chevron-up" : "mdi-chevron-down"
                  }}</v-icon>
                </v-btn>
              </v-card-actions>

              <v-expand-transition>
                <div v-show="show === index">
                  <v-divider></v-divider>
                  <v-card-text>
                    {{ item.text }}
                  </v-card-text>
                </div>
              </v-expand-transition>
            </v-card>
          </v-col>
        </v-row>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      show: null,
      items: [
        {
          titlemessage: "งานอดิเรก",
          message: "",
          text: "อ่านหนังสือ ฟังเพลง เล่นเกม",
          imglink:
            "https://ap-southeast-2-seek-apac.graphassets.com/AEzBCRO50TYyqbV6XzRDQz/FpoRMIqZSAaWOo4P17j2",
        },
        {
          titlemessage: "สิ่งที่ชอบ/ไม่ชอบ",
          message: "",
          text: "สิ่งที่ชอบ: น้ำมะพร้าวปั่น สิ่งที่ไม่ชอบ: หนอน",
          imglink:
            "https://www.shutterstock.com/image-vector/stickman-compliments-oke-like-hand-600nw-2426252569.jpg",
        },
        {
          titlemessage: "กีฬาที่ชอบ",
          message: "",
          text: "ปิงปอง ว่ายน้ำ วิ่ง",
          imglink:
            "https://static.vecteezy.com/system/resources/previews/002/383/003/non_2x/hand-drawn-doodle-sport-collection-vector.jpg",
        },
      ],
    };
  },
  methods: {
    toggleCard(index) {
      this.show = this.show === index ? null : index;
    },
  },
};
</script>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Kanit&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Mitr&display=swap");

* {
  font-family: "Mitr", sans-serif;
}

.row {
  margin: 0;
}
.row2 {
  top: 0;
  left: 0;
  right: 0;
  width: 100%;
  position: absolute;
}

.ali {
  margin: 150px 180px 120px;
}

.text1 {
  margin: 180px 10px 20px;
}

.text2 {
  margin: 20px 140px 10px 10px;
}
.text1 h1 {
  font-weight: 800;
  color: aliceblue;
}
.text1 h2 {
  font-weight: 500;
  color: aliceblue;
}
.text2 h3 {
  font-weight: 400;
  color: rgb(0 159 207);
}
.text1 h1,
.text1 h2,
.text2 h3 {
  line-height: 1.9;
}

.cards {
  margin-top: 90px;
  padding: 30px;
  background-color: #0bd0e2;
}

.sectext2{
  width: 100%;
  display: flex;
  flex-direction: column;
}

.sectext2 .img{
  align-self: center;
}

</style>
