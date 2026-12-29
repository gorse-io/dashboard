<template>
  <!-- eslint-disable vuejs-accessibility/label-has-for -->
  <div class="main-content-container container-fluid px-4">
    <!-- Page Header -->
    <div class="page-header row no-gutters py-4">
      <div class="col-12 col-sm-4 text-center text-sm-left mb-0">
        <span class="text-uppercase page-subtitle">Item ID:</span>
        <h3 class="page-title">{{ item_id }}</h3>
      </div>
    </div>

    <div class="row">
      <div class="col">
        <div class="card card-small mb-4">
          <div class="card-header border-bottom">
            <h6 class="m-0">Information</h6>
          </div>
          <div class="card-body p-0 pb-2">
            <d-list-group flush>
              <d-list-group-item class="p-3" v-if="current_item != null">
                <d-row>
                  <d-col sm="12" md="2">
                    <label>Categories</label>
                  </d-col>
                  <d-col sm="12" md="10">
                    <d-badge outline theme="secondary" v-for="(category, idx) in current_item.Categories" :key="idx">
                      {{ category }}
                    </d-badge>
                  </d-col>
                </d-row>
                <d-row>
                  <d-col sm="12" md="2">
                    <label>Timestamp</label>
                  </d-col>
                  <d-col sm="12" md="10">
                    <label class="text-light">{{
                      format_date_time(current_item.Timestamp)
                    }}</label>
                  </d-col>
                </d-row>
                <d-row>
                  <d-col sm="12" md="2">
                    <label>Labels</label>
                  </d-col>
                  <d-col sm="12" md="10">
                    <div>
                      <highlightjs language='json' :code="stringify(current_item.Labels)" />
                    </div>
                  </d-col>
                </d-row>
                <d-row>
                  <d-col sm="12" md="2">
                    <label>Description</label>
                  </d-col>
                  <d-col sm="12" md="10">
                    <label class="text-light">{{ current_item.Comment }}</label>
                  </d-col>
                </d-row>
              </d-list-group-item>
            </d-list-group>
          </div>
        </div>
      </div>
    </div>

    <!-- Default Light Table -->
    <div class="row" v-if="recommenders.length > 0">
      <div class="col">
        <div class="card card-small mb-4">
          <div class="card-header border-bottom">
            <h6 class="m-0">Item to Item Recommendations</h6>
          </div>
          <div class="card-body border-bottom">
            <d-row>
              <d-col sm="6" md="6">
                <d-input-group prepend="Recommender" class="mb-3">
                  <d-select @change="changeRecommender" :value="recommender">
                    <option v-for="(recommender, idx) in recommenders" :key="idx" :value="recommender">
                      {{ recommender }}
                    </option>
                  </d-select>
                </d-input-group>
              </d-col>
              <d-col sm="6" md="6">
                <d-input-group prepend="Categories" class="mb-3">
                  <d-select @change="changeCategory">
                    <option v-for="(category, idx) in categories" :key="idx" :value="category">
                      {{ category }}
                    </option>
                  </d-select>
                </d-input-group>
              </d-col>
            </d-row>
            <d-input-group prepend="Score">
              <d-input
                v-model="score"
                aria-label="Score"
                @keyup.enter="loadItems"
                placeholder="Expression using score and item (leave blank for default ranking)" />
              <d-input-group-addon append>
                <d-button class="btn-white" @click="loadItems">Apply</d-button>
              </d-input-group-addon>
            </d-input-group>
            <div v-if="error" class="text-danger mt-2" role="alert">{{ error }}</div>
          </div>
          <div class="card-body p-0 pb-3">
            <div class="table-responsive">
              <table class="table mb-0">
                <thead class="bg-light">
                  <tr>
                    <th scope="col" class="border-0">ID</th>
                    <th scope="col" class="border-0">Categories</th>
                    <th scope="col" class="border-0">Timestamp</th>
                    <th scope="col" class="border-0">Labels</th>
                    <th scope="col" class="border-0">Description</th>
                    <th scope="col" class="border-0">Score</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(item, idx) in items" :key="idx">
                    <td>{{ item.ItemId }}</td>
                    <td>
                      <div>
                        <d-badge outline theme="secondary" v-for="(category, idx) in item.Categories" :key="idx">
                          {{ category }}
                        </d-badge>
                      </div>
                    </td>
                    <td>{{ format_date_time(item.Timestamp) }}</td>
                    <td>
                      <span
                        style="font-family: Consolas, Menlo, Monaco, Lucida Console, Liberation Mono, DejaVu Sans Mono, Bitstream Vera Sans Mono, Courier New, monospace, serif">
                        {{ fold(item.Labels) }}
                      </span>
                    </td>
                    <td>{{ item.Comment }}</td>
                    <td>{{ item.Score.toFixed(5) }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
          <div class="card-footer border-top" v-if="last_modified !== undefined">
            <span class="text-muted">Last Update: {{ format_date_time(last_modified) }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';
import moment from 'moment';
import utils from '../utils';

export default {
  data() {
    return {
      item_id: null,
      items: [],
      last_modified: undefined,
      current_item: null,
      recommenders: [],
      recommender: '',
      categories: [''],
      category: '',
      score: '',
      error: '',
      requestId: 0,
    };
  },
  created() {
    this.item_id = this.$route.params.item_id;
  },
  mounted() {
    axios({
      method: 'get',
      url: `/api/item/${this.item_id}`,
    }).then((response) => {
      this.current_item = response.data;
    });
    axios({
      method: 'get',
      url: '/api/dashboard/categories',
    }).then((response) => {
      this.categories = [''].concat(response.data);
    });
    // load config
    axios({
      method: 'get',
      url: '/api/dashboard/config',
    }).then((response) => {
      this.cacheSize = response.data.database.cache_size;
      this.recommenders = response.data.recommend['item-to-item'].map((recommender) => recommender.name);
      if (this.recommenders.length > 0) {
        this.changeRecommender(this.recommenders[0]);
      }
    });
  },
  methods: {
    format_date_time(timestamp) {
      if (timestamp === '') {
        return '';
      }
      return moment(String(timestamp)).format('YYYY/MM/DD HH:mm');
    },
    changeRecommender(value) {
      this.recommender = value;
      this.loadItems();
    },
    changeCategory(value) {
      this.category = value;
      this.loadItems();
    },
    async loadItems() {
      this.requestId += 1;
      const { requestId } = this;
      this.error = '';
      try {
        const response = await axios({
          method: 'get',
          url: `/api/dashboard/item-to-item/${this.recommender}/${this.item_id}`,
          params: {
            category: this.category || null,
            score: this.score.trim() || null,
          },
        });
        if (requestId !== this.requestId) return;
        this.items = response.data;
        this.last_modified = response.headers['last-modified'];
      } catch (error) {
        if (requestId !== this.requestId) return;
        this.items = [];
        this.last_modified = undefined;
        this.error = error.response?.data || error.message;
      }
    },
    fold: utils.fold,
    stringify: utils.stringify,
  },
};
</script>
