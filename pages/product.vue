<template>
  <div class="AdvertisingContentBox" v-if="this.$route.query.id != undefined">
    <b-modal id="bv-modal-Register-Product" hide-footer>
      <template #modal-title> ثبت قیمت پیشنهادی </template>
      <div class="d-block text-center">
        <b-row class="my-1">
          <b-col sm="4">
            <label for="input-valid">قیمت پیشنهادی:</label>
          </b-col>
          <b-col sm="8">
            <b-form-input
              id="input-valid"
              type="number"
              v-model="UserPrice"
              :state="validPrice"
              placeholder="قیمت را به ریال وارد کنید"
            ></b-form-input>
          </b-col>
        </b-row>
      </div>
      <b-button
        style="background-color: #a62626"
        :disabled="!validPrice || isRegistrationSubmitting"
        class="mt-3"
        block
        @click="registerProduct"
        >{{ isRegistrationSubmitting ? 'در حال ثبت...' : 'ثبت پیشنهاد' }}</b-button
      >
      <b-button
        v-if="userRegiter"
        :disabled="isRegistrationSubmitting"
        class="mt-3"
        block
        @click="disregisterProduct"
        >{{ isRegistrationSubmitting ? 'در حال انجام...' : 'حذف پیشنهاد' }}</b-button
      >
    </b-modal>
    <!-- <div @click="backto">برگشت</div> -->
    <div class="SiteMapBox">
      <Map_navigation
        v-for="itm in cat"
        :key="itm.id"
        :id="itm.id"
        :name="itm.name"
      />
      <span>{{ item.title }}</span>
    </div>
    <div class="RightPanel">
      <div class="AdvertisingBox">
        <div class="AdvertisingTitle">{{ item.title }}</div>
        <!-- <div class="AdvertisingCreateTime">5 دقیقه پیش . . .</div> -->
        <div class="AdvertisingButtonBox">
          <div
            class="SubmitAdvertisingButton"
            @click="$bvModal.show('bv-modal-Register-Product')"
            v-if="!userRegiter && isTimeRegister"
          >
            ثبت پیشنهاد
          </div>
          <!-- <div class="SaveAdvertisingButton" @click="registerProduct" v-if="!isTimeRegister">
            خارج زمان ثبت نام
          </div> -->
          <div
            class="SaveAdvertisingButton"
            @click="$bvModal.show('bv-modal-Register-Product')"
            v-if="userRegiter && isTimeRegister"
          >
            ویرایش پیشنهاد
          </div>
          <!-- <div class="SaveAdvertisingButton">نشان کردن</div> -->
          <div class="ShareIconAdvertisingBox">
            <!-- <lord-icon src="https://cdn.lordicon.com/uvqnvwbl.json" colors="primary:#707070" trigger="hover"
              style="width: 26px; height: 26px">
            </lord-icon> -->
          </div>
        </div>
        <div class="AdvertisingInformationBox">
          <!-- <div class="AdvertisingInformationSubBox">
            <div>آخرین بروزرسانی آگهی</div>
            <div>لحظاتی پیش . . .</div>
          </div> -->
          <div class="AdvertisingInformationSubBox">
            <div>کد اموال</div>
            <div>{{ item.code }}</div>
          </div>
          <div class="AdvertisingInformationSubBox">
            <div>قیمت پایه مزایده</div>
            <div>{{ new Intl.NumberFormat().format(item.price) }} ریال</div>
          </div>
          <Item_option_Product
            v-for="itm in item.options"
            :key="itm.id"
            :option_name="itm.key"
            :option_value="itm.value"
          />
        </div>
        <div style="text-align: rtl" class="AdvertisingDescriptionBox">
          <span style="text-align: rtl">توضیحات :</span>
          <p>{{ item.description }}</p>
        </div>
      </div>
    </div>
    <div class="LeftPanel">
      <div
        :class="
          this.FirstImgMain != this.default_no_photo
            ? 'BigImageBox'
            : 'BigImageBoxDontShadow'
        "
      >
        <img :src="FirstImgMain" class="BigImageElement Active" alt="" />
        <img :src="SecondImgMain" class="BigImageElement" alt="" />
        <div class="IndexImageIDBox">
          <div
            v-for="(item_, index) of item.imgs"
            :key="item_"
            :ImageKey="index"
            @click="selectPhotoFromID"
            :class="
              index == 0
                ? 'IndexImageIDSubBox SelectedImageID'
                : 'IndexImageIDSubBox'
            "
          ></div>
        </div>
      </div>
      <div class="SmallImageBox">
        <div
          v-for="(item_, index) of item.imgs"
          :key="item_"
          :ImageKey="index"
          @click="selectPhoto"
          :class="
            index == 0 ? 'SmallImageSubBox SelectedImage' : 'SmallImageSubBox'
          "
        >
          <img :src="item_" alt="" />
        </div>
      </div>
      <div class="RateOrderOfAdvertising">
        <RateOrderOfAdvertisingSubBox
          v-for="itm in item.registrations"
          :key="itm.id"
          :id="itm.User_id"
          :price="itm.Price"
        />
      </div>
    </div>
  </div>
</template>

<script>
import Item_option_Product from '~/components/content/item_option_Product.vue'
import RateOrderOfAdvertisingSubBox from '~/components/content/RateOrderOfAdvertisingBox.vue'
import Map_navigation from '~/components/content/Map_navigation.vue'
export default {
  computed: {
    validPrice() {
      return this.UserPrice >= this.item.price ? true : false
    },
  },
  data() {
    return {
      item: '',
      catergory: '',
      default_no_photo: `${process.env.server_cdn_URL}/private/img/no-photo.png`,
      FirstImgMain: '',
      SecondImgMain: '',
      myuser: '',
      userRegiter: false,
      cat: [],
      fullUser: false,
      isTimeRegister: false,
      UserPrice: '',
      isRegistrationSubmitting: false,
      productLoadRequestId: 0,
    }
  },
  methods: {
    backto() {
      this.$router.go(-1)
    },
    ChangeBigImage(SRC) {
      for (
        let i = 0;
        i < document.getElementsByClassName('BigImageElement').length;
        i++
      )
        document
          .getElementsByClassName('BigImageElement')
          [i].classList.toggle('Active')

      if (this.FirstImgMain == '') {
        this.FirstImgMain = SRC
        this.SecondImgMain = ''
      } else {
        this.SecondImgMain = SRC
        this.FirstImgMain = ''
      }
    },
    async selectPhoto(element) {
      if (element.srcElement.src == undefined) return
      let a = document.querySelectorAll('.SelectedImage')[0]
      let b = element.srcElement.parentElement
      let c = document.querySelectorAll('.IndexImageIDSubBox')
      for (const el of c) {
        if (a.getAttribute('imagekey') == el.getAttribute('imagekey')) {
          el.classList.remove('SelectedImageID')
          a.classList.remove('SelectedImage')
        }
        if (b.getAttribute('imagekey') == el.getAttribute('imagekey')) {
          el.classList.add('SelectedImageID')
          await b.classList.add('SelectedImage')
        }
      }
      this.ChangeBigImage(element.srcElement.src)
    },
    selectPhotoFromID(element) {
      for (
        let i = 0;
        i < document.getElementsByClassName('SelectedImage').length;
        i++
      )
        document
          .getElementsByClassName('SelectedImage')
          [i].classList.remove('SelectedImage')
      for (
        let i = 0;
        i < document.getElementsByClassName('SelectedImageID').length;
        i++
      )
        document
          .getElementsByClassName('SelectedImageID')
          [i].classList.remove('SelectedImageID')

      element.srcElement.classList.add('SelectedImageID')
      for (
        let i = 0;
        i < document.getElementsByClassName('SmallImageSubBox').length;
        i++
      )
        if (
          element.srcElement.getAttribute('ImageKey') ==
          document
            .getElementsByClassName('SmallImageSubBox')
            [i].getAttribute('ImageKey')
        ) {
          document
            .getElementsByClassName('SmallImageSubBox')
            [i].classList.add('SelectedImage')
          this.ChangeBigImage(
            document.getElementsByClassName('SmallImageSubBox')[i].childNodes[0]
              .src
          )
        }
    },
    async registerProduct() {
      if (this.isRegistrationSubmitting) return
      this.isRegistrationSubmitting = true
      try {
        const response = await fetch(
          `${process.env.server_URL}/api/RegisterProduct?Product_id=${this.item.id}&User_id=${this.myuser.id}&User_Price=${this.UserPrice}`,
          {
            credentials: 'include',
          }
        )
        if (!response.ok) {
          throw new Error(`Register product request failed with HTTP ${response.status}`)
        }
        const content = await response.json()
        if (content.res !== true) {
          throw new Error('Register product request returned an unsuccessful result')
        }
        this.userRegiter = true
        this.$bvModal.hide('bv-modal-Register-Product')
        window.location.reload(true)
      } catch (error) {
        console.error('Register product request failed:', error)
        alert('ثبت پیشنهاد با خطا مواجه شد')
      } finally {
        this.isRegistrationSubmitting = false
      }
    },
    async disregisterProduct() {
      if (this.isRegistrationSubmitting) return
      this.isRegistrationSubmitting = true
      try {
        const response = await fetch(
          `${process.env.server_URL}/api/removeRegisterProduct?Product_id=${this.item.id}&User_id=${this.myuser.id}`,
          {
            credentials: 'include',
          }
        )
        if (!response.ok) {
          throw new Error(
            `Remove registration request failed with HTTP ${response.status}`
          )
        }
        const content = await response.json()
        if (content.res !== true) {
          throw new Error('Remove registration request returned an unsuccessful result')
        }
        this.userRegiter = false
        this.$bvModal.hide('bv-modal-Register-Product')
        window.location.reload(true)
      } catch (error) {
        console.error('Remove registration request failed:', error)
        alert('حذف پیشنهاد با خطا مواجه شد')
      } finally {
        this.isRegistrationSubmitting = false
      }
    },

    async loadProduct() {
      const requestId = ++this.productLoadRequestId
      const productId = this.$route.query.id
      const isCurrentRequest = () => requestId === this.productLoadRequestId

      this.item = ''
      this.catergory = ''
      this.FirstImgMain = ''
      this.SecondImgMain = ''
      this.myuser = ''
      this.userRegiter = false
      this.cat = []
      this.isTimeRegister = false
      this.UserPrice = ''

      try {
        const productResponse = await fetch(
          `${process.env.server_URL}/api/product?id=${productId}`
        )
        if (!isCurrentRequest()) return
        if (productResponse.status === 404) {
          alert('آگهی موردنظر پیدا نشد')
          return
        }
        if (!productResponse.ok) {
          throw new Error(`Product request failed with HTTP ${productResponse.status}`)
        }
        const product = await productResponse.json()
        if (!isCurrentRequest()) return
        if (
          !product ||
          typeof product !== 'object' ||
          Array.isArray(product) ||
          !Array.isArray(product.imgs) ||
          !Array.isArray(product.options) ||
          !Array.isArray(product.registrations)
        ) {
          throw new Error('Product response had an invalid shape')
        }
        this.item = product

        const categoryResponse = await fetch(
          `${process.env.server_URL}/api/category?id=${product.category_id}`
        )
        if (!isCurrentRequest()) return
        if (!categoryResponse.ok) {
          throw new Error(`Category request failed with HTTP ${categoryResponse.status}`)
        }
        const category = await categoryResponse.json()
        if (!isCurrentRequest()) return
        this.catergory = category

        const authResponse = await fetch(`${process.env.server_URL}/account/isUser`, {
          headers: { 'Content-Type': 'application/json' },
          credentials: 'include',
        })
        if (!isCurrentRequest()) return
        if (authResponse.status === 401) {
          this.myuser = ''
        } else if (!authResponse.ok) {
          throw new Error(`Session request failed with HTTP ${authResponse.status}`)
        } else {
          const user = await authResponse.json()
          if (!isCurrentRequest()) return
          this.myuser = user
        }

        this.FirstImgMain =
          product.imgs.length > 0 ? product.imgs[0] : this.default_no_photo

        const visitedCategoryIds = new Set()
        const loadCategoryParents = async (categoryId) => {
          if (!isCurrentRequest()) return
          if (visitedCategoryIds.has(categoryId)) {
            throw new Error('Category hierarchy contains a cycle')
          }
          visitedCategoryIds.add(categoryId)

          const response = await fetch(
            `${process.env.server_URL}/api/category?id=${categoryId}`
          )
          if (!isCurrentRequest()) return
          if (!response.ok) {
            throw new Error(`Category parent request failed with HTTP ${response.status}`)
          }
          const parentCategory = await response.json()
          if (!isCurrentRequest()) return
          this.cat.push(parentCategory)
          if (parentCategory.parent != 0) {
            await loadCategoryParents(parentCategory.parent)
          } else {
            this.cat.reverse()
          }
        }
        await loadCategoryParents(product.category_id)
        if (!isCurrentRequest()) return

        const registerTimeResponse = await fetch(
          `${process.env.server_URL}/api/registerTime`
        )
        if (!isCurrentRequest()) return
        if (!registerTimeResponse.ok) {
          throw new Error(`Register time request failed with HTTP ${registerTimeResponse.status}`)
        }
        const registerTime = await registerTimeResponse.json()
        if (!isCurrentRequest()) return
        this.isTimeRegister = registerTime

        if (this.myuser && this.myuser.id) {
          const registrationResponse = await fetch(
            `${process.env.server_URL}/api/checkRegisterProduct?Product_id=${product.id}&User_id=${this.myuser.id}`,
            {
              credentials: 'include',
            }
          )
          if (!isCurrentRequest()) return
          if (!registrationResponse.ok) {
            throw new Error(`Registration status request failed with HTTP ${registrationResponse.status}`)
          }
          const userRegistration = await registrationResponse.json()
          if (!isCurrentRequest()) return
          this.userRegiter = userRegistration
        }

        const registrationsResponse = await fetch(
          `${process.env.server_URL}/api/getRegisters?id=${productId}`
        )
        if (!isCurrentRequest()) return
        if (!registrationsResponse.ok) {
          throw new Error(`Registrations request failed with HTTP ${registrationsResponse.status}`)
        }
        const registrations = await registrationsResponse.json()
        if (!isCurrentRequest()) return
        if (!Array.isArray(registrations)) {
          throw new Error('Registrations response was not an array')
        }
        this.item.registrations = registrations
      } catch (error) {
        if (!isCurrentRequest()) return
        console.error('Product page initialization failed:', error)
        alert('بارگذاری آگهی با خطا مواجه شد')
      }
    },
  },
  mounted() {
    this.loadProduct()
  },
  watch: {
    '$route.query.id'() {
      this.loadProduct()
    },
  },
  components: {
    Item_option_Product,
    RateOrderOfAdvertisingSubBox,
    Map_navigation,
  },
}
</script>

<style>
@import url(@/static/css/siteMap.css);
@import url(@/static/css/advertisingPage.css);

.modal-header .close {
  padding: 1rem 1rem;
  margin: -1rem -1rem -1rem 0rem !important;
}

/* hide arrows
 Chrome, Safari, Edge, Opera */
input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
  -webkit-appearance: none !important;
  margin: 0 !important;
}

/* Firefox */
input[type='number'] {
  -moz-appearance: textfield !important;
}
</style>
