<template>
  <div class="container">
    <div class="left">
      <div class="box">
        <div class="bottom_stand" ref="first"></div>
        <div class="right_stand" ref="second"></div>
        <div class="top_stand" ref="third"></div>
        <div class="rope" ref="five"></div>
        <div class="man" ref="fourth">
          <div class="man_face"></div>
          <div class="man_body">
            <div class="top"></div>
            <div class="top_left"></div>
            <div class="top_right"></div>
            <div class="bottom_left"></div>
            <div class="bottom_right"></div>
          </div>
        </div>
      </div>
    </div>
    <div class="right">
      <div class="logo">
        <div class="chance">Chance: {{ this.chance }}</div>
        <img
          src="https://play-lh.googleusercontent.com/5BH-Iu4mWAyiEIkIubtEO89JAoHiAkRBc4f15YEH0qwpsHr8yMdBWi2oUbpoqGXTNg"
          alt=""
        />
      </div>
      <div class="text">
        <span>{{ this.inline }}</span>
        <!-- <p>{{ this.Showinput }}</p> -->
      </div>
      <div class="keyboard">
        <button
          v-for="key in keyboard"
          @click="buttonText(key)"
          :style="{
            backgroundColor: this.inline.includes(key) ? 'lightgreen' : '',
          }"
        >
          {{ key }}
        </button>
      </div>
    </div>
  </div>
</template>
<script>
import Swal from "sweetalert2";
export default {
  data() {
    return {
      Showinput: null,
      keyshow: "",
      inline: "",
      chance: 5,
      keyboard: [
        "A",
        "B",
        "C",
        "D",
        "E",
        "F",
        "G",
        "H",
        "I",
        "J",
        "K",
        "L",
        "M",
        "N",
        "O",
        "P",
        "Q",
        "R",
        "S",
        "T",
        "U",
        "V",
        "W",
        "X",
        "Y",
        "Z",
      ],
      AnimalName: [
        "Lion",
        "Tiger",
        "Elephant",
        "Giraffe",
        "Zebra",
        "Kangaroo",
        "Panda",
        "Gorilla",
        "Dolphin",
        "Whale",
        "Bear",
        "Fox",
        "Wolf",
        "Deer",
        "Rabbit",
        "Horse",
        "Penguin",
        "Owl",
        "Eagle",
        "Crocodile",
      ],
    };
  },
  methods: {
    buttonText(key) {
      this.keyshow = key;
      this.MatchUserinput();
    },
    MatchUserinput() {
      let newinline = "";
      let foundMatch = false;

      for (let i = 0; i < this.Showinput.length; i++) {
        if (this.Showinput[i] === this.keyshow) {
          newinline += this.keyshow + " ";
          foundMatch = true;
        } else if (this.inline.includes(this.Showinput[i])) {
          newinline += this.Showinput[i] + " ";
          // console.log(newinline, "elseif");
        } else {
          newinline += "_ ";
        }
      }
      this.inline = newinline;
      console.log(newinline, "new");
      if (!foundMatch) {
        this.chance--;
        if (this.chance == 4) {
          this.$refs.first.style.display = `block`;
          // console.log("4 chance");
        } else if (this.chance == 3) {
          this.$refs.second.style.display = `block`;
          // console.log("3 chnace");
        } else if (this.chance == 2) {
          this.$refs.third.style.display = `block`;
          // console.log("2 chnace");
        } else if (this.chance == 1) {
          this.$refs.fourth.style.display = `block`;
          // console.log("1 chnace");
        }
        if (this.chance === 0) {
          this.$refs.five.style.display = `block`;
          // window.location.reload();
          Swal.fire({
            title: "Game Over!",
            text: "The correct word was: " + this.Showinput,
            icon: "error",
            confirmButtonText: "Try Again",
          }).then(() => {
            window.location.reload();
          });
        }
      } else if (!this.inline.includes("_")) {
        Swal.fire({
          title: "You Win!",
          text: "Congratulations! You guessed the word: " + this.Showinput,
          icon: "success",
          confirmButtonText: "Play Again",
        }).then(() => {
          window.location.reload();
        });
      }
    },
    RamdomAnimalInput() {
      let input = Math.floor(Math.random() * this.AnimalName.length + 1);
      this.Showinput = this.AnimalName[input].toUpperCase();
      for (let i = 0; i < this.Showinput.length; i++) {
        this.inline += "_ ";
      }
      // this.chance = this.Showinput.length;
    },
  },
  created() {
    this.RamdomAnimalInput();
  },
};
</script>
<style lang="scss" scoped>
.container {
  height: 100%;
  min-height: 100vh;
  width: 100%;
  display: flex;
  .left {
    width: 50%;
    height: 100vh;
    background-color: #f0f0f0;
    display: grid;
    place-items: center;
    .box {
      width: 80%;
      height: 80%;
      padding: 1rem;
      border: 1px solid #ccc;
      border-radius: 0.5rem;
      background-color: white;
      position: relative;
      .bottom_stand {
        display: none;
        height: 1rem;
        background-color: #000;
        position: absolute;
        bottom: 2rem;
        width: 95%;
      }
      .right_stand {
        display: none;
        height: 85%;
        width: 1rem;
        background: #000;
        position: absolute;
        left: 2rem;
        top: 3rem;
      }
      .top_stand {
        display: none;
        height: 1rem;
        background-color: #000;
        position: absolute;
        top: 4rem;
        width: 80%;
      }
      .rope {
        display: none;
        width: 0.3rem;
        height: 5rem;
        background: #000;
        position: absolute;
        left: 17rem;
        top: 5rem;
      }
      .man {
        display: none;
        height: 80%;
        width: 60%;
        .man_face {
          height: 5rem;
          background-color: rgba(0, 229, 255, 0.749);
          width: 5rem;
          border-radius: 50%;
          border: 0.5rem solid black;
          position: absolute;
          left: 14.8rem;
          top: 10rem;
        }
        .man_body {
          height: 15rem;
          width: 10rem;
          // background-color: aquamarine;
          position: absolute;
          top: 15rem;
          left: 12rem;
          .top {
            height: 8rem;
            width: 0.5rem;
            background-color: #000;
            position: absolute;
            left: 50%;
            top: -0.1rem;
          }
          .top_left {
            height: 0.5rem;
            width: 4rem;
            background-color: #000;
            transform: rotate(-45deg);
            top: 1rem;
            position: absolute;
            left: 1.5rem;
          }
          .top_right {
            height: 0.5rem;
            width: 4rem;
            background-color: #000;
            transform: rotate(-135deg);
            top: 1rem;
            position: absolute;
            right: 1rem;
          }
          .bottom_left {
            height: 0.5rem;
            width: 4rem;
            background-color: #000;
            transform: rotate(-45deg);
            bottom: 6rem;
            position: absolute;
            left: 1.9rem;
          }
          .bottom_right {
            height: 0.5rem;
            width: 4rem;
            background-color: #000;
            transform: rotate(-135deg);
            bottom: 6rem;
            position: absolute;
            right: 1.5rem;
          }
        }
      }
    }
  }
  .right {
    width: 50%;
    height: 100vh;
    background-color: #e0e0e0;
    display: flex;
    flex-direction: column;
    padding: 2rem 4rem;
    .logo {
      display: flex;
      justify-content: space-between;
      padding: 2rem;
      align-items: center;
      font-size: 1.25rem;
      img {
        display: none;
        width: 3rem;
        height: 4rem;
        object-fit: contain;
      }
    }

    .keyboard {
      padding: 2rem;
      width: 100%;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      height: 50%;
      button {
        width: 12%;
        height: 20%;
        font-size: 1.5rem;
        margin: 0.2rem;
        cursor: pointer;
        border: none;
        border-radius: 1rem;
        color: rgb(0, 0, 0, 0.7);
      }
    }
    .text {
      display: grid;
      place-items: center;
      color: #000;
      height: 20%;
      cursor: pointer;
      padding-bottom: 2rem;
      .chance {
        font-size: 1.5rem;
        font-weight: 800;
      }
      span {
        font-size: 2rem;
        /* margin-right: 0.5rem; */
      }
    }
  }
}
@media (max-width: 768px) {
  .container {
    flex-direction: column;
    .left,
    .right {
      width: 100%;
      height: 50vh;
    }
    .right {
      .logo {
        img {
          display: block;
        }
      }
      .keyboard {
        button {
          width: 14%;
          height: 14%;
          font-size: 1.2rem;
        }
      }
      .text {
        span {
          font-size: 1.5rem;
        }
      }
    }
  }
}
@media screen and (max-width: 1280px) {
  .container {
    .left,
    .right {
      height: 60vh;
    }
  }
}
</style>
