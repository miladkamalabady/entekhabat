<template>
  <div class="user-access-management" dir="rtl">
    <div v-if="!settingsPage">
    <div class="page-header">
      <div>
        <h2>مدیریت دسترسی و منطقه کاربران</h2>
        <p>در این صفحه ادمین یا عضو هیأت نظارت استانی می‌تواند نقش و منطقه کاربران مجاز را ویرایش کند.</p>
      </div>
      <button class="btn btn-outline-primary" :disabled="loading" @click="loadInitialData">
        {{ loading ? 'در حال بروزرسانی...' : 'بروزرسانی لیست' }}
      </button>
    </div>

    <div class="filters-card">
      <div class="form-group"><label>کد ملی</label><input v-model.trim="filters.nationalId" type="text" inputmode="numeric" maxlength="10" @keyup.enter="onFilterChange"></div>
      <div class="form-group"><label>کد پرسنلی</label><input v-model.trim="filters.personnelCode" type="text" inputmode="numeric" @keyup.enter="onFilterChange"></div>
      <div class="form-group"><label>نام خانوادگی</label><input v-model.trim="filters.lastName" type="text" @keyup.enter="onFilterChange"></div>
      <div class="form-group">
        <label>فیلتر نقش</label>
        <select v-model="filters.role" @change="onFilterChange">
          <option value="">همه نقش‌ها</option>
          <option v-for="role in roleFilterOptions" :key="role.value" :value="role.value">
            {{ role.text }}
          </option>
        </select>
      </div>
      <div class="form-group">
        <label>فیلتر استان</label>
        <select v-model="filters.provinceCode" @change="filters.regionId = ''; onFilterChange()">
          <option value="">همه استان‌ها</option>
          <option v-for="province in visibleProvinces" :key="province.id" :value="String(province.id)">
            {{ province.name }}
          </option>
        </select>
      </div>
      <div class="form-group">
        <label>منطقه</label>
        <select v-model="filters.regionId" @change="onFilterChange" :disabled="!filters.provinceCode">
          <option value="">همه مناطق</option>
          <option v-for="area in (areasByProvince[filters.provinceCode] || [])" :key="area.id" :value="String(area.id)">{{ area.name }}</option>
        </select>
      </div>
      <div class="form-group">
        <button class="btn btn-primary" @click="onFilterChange">جستجو</button>
        <button class="btn btn-light" @click="resetUserFilters">پاک کردن فیلترها</button>
      </div>
    </div>
    </div>
    <div v-if="settingsPage && currentUserRole === 'ADMIN'" class="region-votes-card">
      <div class="list-header">
        <h3>گزارش تعیین تکلیف حوزه‌های رأی‌گیری استان‌ها</h3>
        <button class="btn btn-outline-primary" :disabled="mappingProgressLoading" @click="loadMappingProgress">بروزرسانی گزارش</button>
      </div>
      <b-alert v-if="mappingProgressError" show variant="danger">{{ mappingProgressError }}</b-alert>
      <div v-if="mappingProgressLoading">در حال دریافت گزارش...</div>
      <template v-else-if="mappingProgressLoaded && !mappingProgressError">
        <p>استان‌های دارای مناطق تعیین تکلیف نشده: {{ mappingProgress.filter(p => p.pending.length > 0).length }}</p>
        <div class="table-responsive"><table class="region-votes-table">
          <thead><tr><th>استان</th><th>مناطق ۱ تا ۹۹۹ نفر</th><th>تعیین تکلیف شده</th><th>باقی‌مانده</th><th>مناطق باقی‌مانده</th><th>وضعیت</th></tr></thead>
          <tbody><tr v-for="p in mappingProgress" :key="p.code">
            <td>{{ p.name }}</td><td>{{ p.total }}</td><td>{{ p.total - p.pending.length }}</td><td>{{ p.pending.length }}</td>
            <td><div v-for="r in p.pending" :key="r.regionId">{{ r.regionName }} ({{ r.memberCount }} نفر)</div><span v-if="!p.pending.length">---</span></td>
            <td>{{ p.pending.length ? 'ناقص' : 'تکمیل' }}</td>
          </tr></tbody>
        </table></div>
        <p v-if="!mappingProgress.length">هیچ منطقه مشمول تعیین حوزه یافت نشد.</p>
      </template>
    </div>
    <div v-if="settingsPage && canManageRegionMaxVotes" class="region-votes-card">
      <div class="list-header">
        <div>
          <h3>تنظیم تعداد رأی مجاز مناطق</h3>
          <p>ناظر استان می‌تواند مشخص کند کاربران هر منطقه حداکثر به چند نفر رأی بدهند. </p>
        </div>
        <button class="btn btn-outline-primary" :disabled="loading" @click="loadInitialData">بروزرسانی مناطق</button>
      </div>

      <div class="region-votes-controls">
        <div class="form-group">
          <label>استان</label>
          <select v-model="maxVotesProvinceCode" :disabled="isProvinceSupervisor" @change="syncRegionVoteDefaults">
            <option value="" disabled>انتخاب استان</option>
            <option v-for="province in visibleProvinces" :key="province.id" :value="String(province.id)">
              {{ province.name }}
            </option>
          </select>
        </div>
      </div>

      <div v-if="!maxVotesProvinceAreas.length" class="state-message">برای این استان منطقه‌ای یافت نشد.</div>
      <div v-else class="table-responsive">
        <table class="region-votes-table">
          <thead>
            <tr>
              <th>کد منطقه</th>
              <th>نام منطقه</th>
              <th>واجدین رأی</th>
              <th>تعداد رأی مجاز</th>
              <th>تنظیم سهمیه</th>
              <th>عملیات</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="area in maxVotesProvinceAreas" :key="area.id">
              <td>{{ area.id }}</td>
              <td>{{ area.name }}</td>
              <td>{{ regionStatsLoaded ? (voterCountByRegion[area.id] || 0) : 'در انتظار آمار' }}</td>
              <td>{{ area.allowedVotes || 0 }}</td>
              <td>
                <input v-model.number="area.maxVotes" class="max-votes-input" type="number" min="1" max="50">
              </td>
              <td>
                <button class="btn btn-sm btn-success" :disabled="regionMaxVotesSaving === String(area.id)"
                  @click="saveAreaMaxVotes(area)">
                  {{ regionMaxVotesSaving === String(area.id) ? 'در حال ذخیره...' : 'ذخیره' }}
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
    <div v-if="settingsPage && canManageRegionMaxVotes" class="region-votes-card">
      <h3>تعیین حوزه رأی‌گیری مناطق کمتر از هزار واجد رأی</h3>
      <p>مقصد باید در همین استان و دارای بیش از هزار واجد رأی باشد.</p>
      <b-alert v-if="mappingError" show variant="danger">{{ mappingError }}</b-alert>
      <b-alert v-if="!mappingWindowOpen" show variant="warning">ثبت نگاشت فقط پس از پایان ثبت‌نام و قبل از رأی‌گیری مجاز است.</b-alert>
      <div class="table-responsive"><table class="region-votes-table">
        <thead><tr><th>منطقه مبدأ</th><th>واجدین رأی</th><th>حوزه مقصد</th><th>عملیات</th></tr></thead>
        <tbody><tr v-for="area in mappingRows.filter(r => Number(r.memberCount) > 0 && Number(r.memberCount) < 1000)" :key="area.regionId">
          <td>{{ area.regionName }}</td><td>{{ area.memberCount }}</td>
          <td><select v-model="mappingTargets[area.regionId]" :disabled="!mappingWindowOpen">
            <option :value="null">انتخاب منطقه</option>
            <option v-for="target in mappingRows.filter(r => Number(r.memberCount) > 1000 && !r.targetRegionId)" :key="target.regionId" :value="target.regionId">{{ target.regionName }} ({{ target.memberCount }})</option>
          </select><small v-if="area.targetRegionName"> مقصد فعلی: {{ area.targetRegionName }}</small></td>
          <td><button class="btn btn-success btn-sm" :disabled="!mappingWindowOpen || !mappingTargets[area.regionId] || mappingSaving" @click="saveMapping(area.regionId)">ثبت</button></td>
        </tr></tbody>
      </table></div>
    </div>
    <div v-if="!settingsPage">
    <div v-if="editMode" class="edit-card">
      <div class="edit-card-header">
        <div>
          <h3>ویرایش کاربر</h3>
          <span>کد ملی: {{ formData.national_id }} | کد پرسنلی: {{ formData.personnel_code || '---' }}</span>
        </div>
        <button type="button" class="btn btn-light" @click="cancelEdit">بستن</button>
      </div>

      <form class="edit-form" @submit.prevent="saveUser">
        <div class="form-group">
          <label>نقش کاربر</label>
          <select v-model="formData.roles" required>
            <option v-for="role in roleOptions" :key="role.value" :value="role.value">
              {{ role.text }}
            </option>
          </select>
        </div>
        <div class="form-group">
          <label>استان</label>
          <select v-model="selectedProvinceCode" required @change="onProvinceChange">
            <option value="" disabled>انتخاب استان</option>
            <option v-for="province in visibleProvinces" :key="province.id" :value="String(province.id)">
              {{ province.name }}
            </option>
          </select>
        </div>
        <div class="form-group">
          <label>منطقه</label>
          <select v-model="formData.region_id" required :disabled="!selectedProvinceCode">
            <option value="" disabled>انتخاب منطقه</option>
            <option v-for="area in selectedProvinceAreas" :key="area.id" :value="String(area.id)">
              {{ area.name }}
            </option>
          </select>

        </div>
        <div class="form-actions">
          <button type="submit" class="btn btn-success" :disabled="saving">
            {{ saving ? 'در حال ذخیره...' : 'ذخیره تغییرات' }}
          </button>
          <button type="button" class="btn btn-outline-secondary" :disabled="saving" @click="cancelEdit">
            انصراف
          </button>
        </div>
      </form>
    </div>

    <div class="user-list-card">
      <div class="list-header">
        <h3>لیست کاربران</h3>
        <span>{{ total }} کاربر (صفحه {{ page }} از {{ totalPages }})</span>
      </div>

      <div v-if="loading" class="state-message">در حال دریافت کاربران از دیتابیس...</div>
      <div v-else-if="!pagedUsers.length" class="state-message">کاربری برای نمایش یافت نشد.</div>

      <div v-else class="table-responsive">
        <table class="users-table">
          <thead>
            <tr>
              <th>کد ملی</th>
              <th>نام</th>
              <th>نام خانوادگی</th>
              <th>کد پرسنلی</th>
              <th>استان</th>
              <th>منطقه</th>
              <th>تحصیلات</th>
              <th>تاریخ عضویت</th>
              <th>سنوات</th>
              <th>نقش</th>
              <th v-if="currentUserRole === 'ADMIN'">رمز اجرایی</th>
              <th v-if="currentUserRole === 'ADMIN'">رمز نظارت</th>
              <th>تاریخ ایجاد</th>
              <th>عملیات</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="user in pagedUsers" :key="user.id">
              <td>{{ user.national_id }}</td>
              <td>{{ user.first_name }}</td>
              <td>{{ user.last_name }}</td>
              <td>{{ user.personnel_code || '---' }}</td>
              <td>{{ user.provinceName || '---' }}</td>
              <td>{{ user.regionName || '---' }}</td>
              <td>{{ user.education || '---' }}</td>
              <td>{{ user.membership_date || '---' }}</td>
              <td>{{ user.yearsOfService != null ? user.yearsOfService : '---' }}</td>
              <td><span class="role-badge">{{ getRoleName(user.roles) }}</span></td>
              <td v-if="currentUserRole === 'ADMIN'">
                <div v-if="user.executivePass" class="pass-cell">
                  <span v-if="revealedPasswords.has(user.id + '_exec')" class="box-credential">{{ user.executivePass }}</span>
                  <span v-else class="box-credential masked">●●●●●●●</span>
                  <button class="btn-reveal" @click="togglePass(user.id + '_exec')">
                    {{ revealedPasswords.has(user.id + '_exec') ? 'پنهان' : 'نمایش' }}
                  </button>
                </div>
                <span v-else class="text-muted">---</span>
              </td>
              <td v-if="currentUserRole === 'ADMIN'">
                <div v-if="user.supervisorPass" class="pass-cell">
                  <span v-if="revealedPasswords.has(user.id + '_sup')" class="box-credential box-password">{{ user.supervisorPass }}</span>
                  <span v-else class="box-credential box-password masked">●●●●●●●</span>
                  <button class="btn-reveal" @click="togglePass(user.id + '_sup')">
                    {{ revealedPasswords.has(user.id + '_sup') ? 'پنهان' : 'نمایش' }}
                  </button>
                </div>
                <span v-else class="text-muted">---</span>
              </td>
              <td>{{ user.created_at || '---' }}</td>
              <td>
                <button class="btn btn-sm btn-primary" @click="editUser(user)">ویرایش</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- صفحه‌بندی -->
      <div v-if="totalPages > 1" class="pagination-bar">
        <button class="pg-btn" :disabled="page <= 1" @click="changePage(1)">«</button>
        <button class="pg-btn" :disabled="page <= 1" @click="changePage(page - 1)">‹</button>

        <button v-for="p in pageNumbers" :key="p"
          class="pg-btn" :class="{ active: p === page }"
          @click="changePage(p)">{{ p }}</button>

        <button class="pg-btn" :disabled="page >= totalPages" @click="changePage(page + 1)">›</button>
        <button class="pg-btn" :disabled="page >= totalPages" @click="changePage(totalPages)">»</button>

        <select class="pg-per-page" v-model.number="perPage" @change="onPerPageChange">
          <option :value="20">۲۰ در صفحه</option>
          <option :value="50">۵۰ در صفحه</option>
          <option :value="100">۱۰۰ در صفحه</option>
        </select>
      </div>
    </div>
    </div>
  </div>
</template>

<script>
import { apiUrlrtb } from "../../constants/config";
import { mapGetters, mapMutations, mapActions } from "vuex";
export default {
  name: 'UsersManagment',
  data() {
    return {
      mappingProgress: [], mappingProgressLoading: false, mappingProgressLoaded: false, mappingProgressError: '',
      mappingRows: [], mappingTargets: {}, mappingWindowOpen: false, mappingError: "", mappingSaving: false,
      users: [],
      provinces: [],
      areasByProvince: {},
      loading: false,
      saving: false,
      searchLoading: false,
      editMode: false,
      selectedProvinceCode: '',
      maxVotesProvinceCode: '',
      regionMaxVotesSaving: '',
      revealedPasswords: new Set(),
      // صفحه‌بندی سرور
      page: 1,
      perPage: 50,
      total: 0,
      totalPages: 1,
      voterCountsByRegion: {},
      allowedVotesByRegionData: {},
      regionStatsLoaded: false,
      searchInput: '',
      searchDebounce: null,
      userRequestId: 0,
      filters: {
        nationalId: '',
        personnelCode: '',
        lastName: '',
        regionId: '',
        role: '',
        provinceCode: ''
      },
      formData: {
        national_id: '',
        personnel_code: '',
        region_id: '',
        roles: 'VOTER'
      },
      roleOptions: [
        { value: 'ADMIN', text: 'کاربر ادمین' },
        { value: 'SUPERVISOR', text: 'کاربر نظارت' },
        { value: 'EXECUTIVE', text: 'کاربر اجرایی' },
        { value: 'CANDIDATE', text: 'کاندید' },
        { value: 'VOTER', text: 'کاربر عادی' }
      ]
    }
  },
  computed: {
    ...mapGetters(["currentUser"]),
    roleFilterOptions() {
      return [...this.roleOptions, { value: 'PROVINCE_SUPERVISOR', text: 'کاربر نظارت استانی' }];
    },
    settingsPage() { return this.$route.name === "region-voting-settings"; },
    currentUserRole() {
      const roles = this.currentUser?.roles;
      return Array.isArray(roles) ? (roles[0] || '') : (roles || '');
    },
    currentUserRegionId() {
      return String(this.currentUser?.regionId || '');
    },
    isProvinceSupervisor() {
      return this.currentUserRole === 'SUPERVISOR' && this.currentUserRegionId.endsWith('00');
    },canManageRegionMaxVotes() {
      return this.currentUserRole === 'ADMIN' || this.isProvinceSupervisor;
    },
    currentUserProvinceCode() {
      return this.isProvinceSupervisor ? this.currentUserRegionId.slice(0, -2) : '';
    },
    visibleProvinces() {
      if (!this.isProvinceSupervisor) return this.provinces;
      return this.provinces.filter(province => String(province.id) === this.currentUserProvinceCode);
    },
    selectedProvinceAreas() {
      return this.areasByProvince[this.selectedProvinceCode] || [];
    }, maxVotesProvinceAreas() {
      return (this.areasByProvince[this.maxVotesProvinceCode] || [])
        .filter(area => !String(area.id || '').endsWith('00'));
    },
    voterCountByRegion() {
      return this.voterCountsByRegion || {};
    },
    allowedVotesByRegion() {
      return this.allowedVotesByRegionData || {};
    },
    pagedUsers() {
      return this.users;
    },
    pageNumbers() {
      const pages = this.totalPages;
      const cur   = this.page;
      const delta = 2;
      const range = [];
      for (let i = Math.max(1, cur - delta); i <= Math.min(pages, cur + delta); i++) {
        range.push(i);
      }
      return range;
    }
  },
  mounted() {
    this.loadInitialData();
    this.loadMappingProgress();
    if (this.settingsPage && this.isProvinceSupervisor) this.loadMappings();
  },
  watch: { settingsPage(value) { clearTimeout(this.searchDebounce); this.loadInitialData(); if (value) this.loadMappingProgress(); if (value && this.canManageRegionMaxVotes) this.loadMappings(); }, maxVotesProvinceCode() { if (this.settingsPage && this.canManageRegionMaxVotes) this.loadMappings(); } },
  methods: {
    ...mapMutations(["setsidebarVisible"]),
    ...mapActions(["getUsers", "updateUser", "getRegions","saveRegionMaxVotes"]),
    async mappingRequest(path, body) {
      const token = this.currentUser?.token || JSON.parse(localStorage.getItem('user') || '{}')?.token;
      const response = await fetch(apiUrlrtb + '/api/' + path, { method: body ? 'POST' : 'GET', headers: { Authorization: 'Bearer ' + token, 'Content-Type': 'application/json' }, ...(body ? { body: JSON.stringify(body) } : {}) });
      const data = await response.json();
      if (!response.ok || !data.status) throw new Error(data.message || 'دسترسی یا عملیات ناموفق');
      return data;
    },
    async loadMappingProgress() {
      if (!this.settingsPage || this.currentUserRole !== 'ADMIN' || this.mappingProgressLoading) return;
      this.mappingProgressLoading = true;
      this.mappingProgressError = '';
      try {
        const response = await this.mappingRequest('regionMappingProgress');
        const groups = {};
        for (const r of (response.data || [])) {
          const key = String(r.provinceCode);
          if (!groups[key]) groups[key] = { code: key, name: r.provinceName || key, total: 0, pending: [] };
          groups[key].total++;
          if (r.targetRegionId == null) groups[key].pending.push(r);
        }
        this.mappingProgress = Object.values(groups).sort((a,b) => b.pending.length - a.pending.length);
        this.mappingProgressLoaded = true;
      } catch(e) { this.mappingProgressError = e.message; this.mappingProgressLoaded = false; }
      finally { this.mappingProgressLoading = false; }
    },
    async loadMappings() {
      try {
        this.mappingError = '';
        if (!this.maxVotesProvinceCode) return;
        const selectedProvince = this.maxVotesProvinceCode;
        this.mappingRows = [];
        this.mappingWindowOpen = false;
        const data = await this.mappingRequest('provincialRegionMappings?provinceCode=' + encodeURIComponent(selectedProvince));
        if (selectedProvince !== this.maxVotesProvinceCode) return;
        this.mappingRows = data.data || [];
        this.mappingWindowOpen = !!data.canMap;
        this.mappingTargets = Object.fromEntries(this.mappingRows.map(r => [r.regionId, r.targetRegionId || null]));
      } catch(e) { this.mappingError = e.message; }
    },
    async saveMapping(sourceRegionId) {
      this.mappingSaving = true;
      try {
        await this.mappingRequest('setProvincialRegionMapping', { sourceRegionId, targetRegionId: this.mappingTargets[sourceRegionId] });
        await this.loadMappings();
        await this.loadMappingProgress();
        this.showToast('حوزه مقصد ذخیره شد.', 'success');
      } catch(e) { this.mappingError = e.message; }
      finally { this.mappingSaving = false; }
    },
    async loadInitialData() {
      const requestId = ++this.userRequestId;
      const includeRegionStats = this.settingsPage;
      if (includeRegionStats) this.regionStatsLoaded = false;
      this.loading = true;
      try {
        const [usersRes, regionsResponse] = await Promise.all([
          this.getUsers({ page: this.page, limit: this.perPage, nationalIdFilter: this.filters.nationalId || undefined, personnelCode: this.filters.personnelCode || undefined, lastName: this.filters.lastName || undefined, filterRegionId: this.filters.regionId || undefined, role: this.filters.role || undefined, filterProvinceCode: this.filters.provinceCode || undefined, includeRegionStats: this.settingsPage }),
          this.getRegions()
        ]);

        if (requestId !== this.userRequestId) return;
        if (!usersRes?.status) throw new Error('خطا در دریافت اطلاعات کاربران');
        this.regionStatsLoaded = includeRegionStats && !!usersRes?.meta?.voterCountByRegion;
        this.users      = Array.isArray(usersRes?.data) ? usersRes.data : [];
        this.total      = usersRes?.meta?.total ?? this.users.length;
        this.totalPages = usersRes?.meta?.pages  ?? 1;
        this.voterCountsByRegion = usersRes?.meta?.voterCountByRegion || {};
        this.allowedVotesByRegionData = usersRes?.meta?.allowedVotesByRegion || {};

        this.provinces       = regionsResponse?.data || [];
        this.areasByProvince = regionsResponse?.areasByProvince || {};

        if (this.isProvinceSupervisor) {
          this.filters.provinceCode = this.currentUserProvinceCode;
          this.maxVotesProvinceCode = this.currentUserProvinceCode;
        } else if (!this.maxVotesProvinceCode && this.visibleProvinces.length) {
          this.maxVotesProvinceCode = String(this.visibleProvinces[0].id);
        }
        this.syncRegionVoteDefaults();
        this.applyRegionVoteStats();
      } catch (error) {
        this.$bvToast.toast("خطا در بارگذاری کاربران", { title: "خطا", variant: "danger", solid: true });
      } finally {
        if (requestId === this.userRequestId) this.loading = false;
      }
    },
    async fetchUsers() {
      const requestId = ++this.userRequestId;
      this.loading = true;
      try {
        const res       = await this.getUsers({ page: this.page, limit: this.perPage, nationalIdFilter: this.filters.nationalId || undefined, personnelCode: this.filters.personnelCode || undefined, lastName: this.filters.lastName || undefined, filterRegionId: this.filters.regionId || undefined, role: this.filters.role || undefined, filterProvinceCode: this.filters.provinceCode || undefined, includeRegionStats: this.settingsPage });
        if (requestId !== this.userRequestId) return;
        this.users      = Array.isArray(res?.data) ? res.data : [];
        this.total      = res?.meta?.total ?? this.users.length;
        this.totalPages = res?.meta?.pages  ?? 1;
        this.voterCountsByRegion = res?.meta?.voterCountByRegion || {};
        this.allowedVotesByRegionData = res?.meta?.allowedVotesByRegion || {};
      } catch (error) {
        if (requestId === this.userRequestId) this.$bvToast.toast('خطا در دریافت کاربران', { title: 'خطا', variant: 'danger', solid: true });
      } finally {
        if (requestId === this.userRequestId) {
          this.loading = false;
          this.searchLoading = false;
        }
      }
    },
    applyRegionVoteStats() {
      Object.keys(this.areasByProvince).forEach(code => {
        this.areasByProvince[code] = this.areasByProvince[code].map(area => ({
          ...area,
          allowedVotes: area.allowedVotes ?? this.allowedVotesByRegion?.[area.id] ?? 0
        }));
      });
    },
    changePage(p) {
      if (p < 1 || p > this.totalPages) return;
      this.page = p;
      this.fetchUsers();
    },
    onPerPageChange() {
      this.page = 1;
      this.fetchUsers();
    },
    resetUserFilters() {
      this.filters = { nationalId: '', personnelCode: '', lastName: '', regionId: '', role: '', provinceCode: this.isProvinceSupervisor ? this.currentUserProvinceCode : '' };
      this.onFilterChange();
    },
    onFilterChange() {
      if (this.filters.personnelCode && !/^\d+$/.test(this.filters.personnelCode)) {
        this.$bvToast.toast('کد پرسنلی باید عددی باشد', { title: 'خطا', variant: 'danger', solid: true });
        return;
      }
      clearTimeout(this.searchDebounce);
      this.page = 1;
      this.fetchUsers();
    },
    onSearchInput() {
      this.searchLoading = true;
      clearTimeout(this.searchDebounce);
      this.searchDebounce = setTimeout(() => {
        this.page = 1;
        this.fetchUsers();
      }, 1000);
    },
    clearSearch() {
      clearTimeout(this.searchDebounce);
      this.searchInput = '';
      this.page = 1;
      this.fetchUsers();
    },
    syncRegionVoteDefaults() {
      this.maxVotesProvinceAreas.forEach(area => {
        const parsedMaxVotes = Number(area.maxVotes);
        if (!parsedMaxVotes || parsedMaxVotes < 1) {
          this.$set(area, 'maxVotes', 1);
        }
      });
    },
    async saveAreaMaxVotes(area) {
      const maxVotes = Number(area.maxVotes);
      if (!area?.id || !Number.isInteger(maxVotes) || maxVotes < 1 || maxVotes > 50) {
        this.showToast('تعداد رأی مجاز باید عددی بین ۱ تا ۵۰ باشد.', 'warning');
        return;
      }
      if (this.isProvinceSupervisor && String(this.maxVotesProvinceCode) !== this.currentUserProvinceCode) {
        this.showToast('اعضای هیأت نظارت استانی فقط مجاز به ویرایش مناطق استان خود هستند.', 'warning');
        return;
      }

      this.regionMaxVotesSaving = String(area.id);
      try {
        const response = await this.saveRegionMaxVotes({
          region_id: area.id,
          maxVotes
        });
        if (!response?.status) {
          throw new Error('Save max votes failed');
        }
        this.$set(area, 'maxVotes', maxVotes);
        this.showToast('تعداد رأی مجاز منطقه ذخیره شد.', 'success');
      } catch (error) {
        
        this.showToast('ذخیره تعداد رأی مجاز انجام نشد. دوباره تلاش کنید.', 'danger');
      } finally {
        this.regionMaxVotesSaving = '';
      }
    },
    editUser(user) {
      this.formData = {
        national_id: user.national_id,
        personnel_code: user.personnel_code,
        region_id: user.region_id ? String(user.region_id) : '',
        roles: user.roles || 'VOTER'
      };
      this.selectedProvinceCode = user.provinceCode ? String(user.provinceCode) : this.findProvinceCodeByRegion(user.region_id);
      this.editMode = true;
      this.$nextTick(() => window.scrollTo({ top: 0, behavior: 'smooth' }));
    },
    onProvinceChange() {
      const areas = this.selectedProvinceAreas;
      this.formData.region_id = areas.length ? String(areas[0].id) : '';
    },
    findProvinceCodeByRegion(regionId) {
      const region = String(regionId || '');
      const province = this.visibleProvinces.find(item => region.startsWith(String(item.id)));
      return province ? String(province.id) : '';
    },
    async saveUser() {
      if (!this.formData.national_id || !this.formData.region_id || !this.formData.roles) {
        this.showToast('لطفاً نقش و منطقه کاربر را کامل انتخاب کنید.', 'warning');
        return;
      }
      if (this.isProvinceSupervisor && String(this.selectedProvinceCode) !== this.currentUserProvinceCode) {
        this.showToast('اعضای هیأت نظارت استانی فقط مجاز به ویرایش کاربران استان خود هستند.', 'warning');
        return;
      }

      this.saving = true;
      try {
        const response = await this.updateUser({
          national_id: this.formData.national_id,
          region_id: this.formData.region_id,
          roles: this.formData.roles
        });

        if (response === false) {
          throw new Error('Update failed');
        }
        this.cancelEdit();
      } catch (error) {
        this.showToast('ذخیره تغییرات انجام نشد. دوباره تلاش کنید.', 'danger');
      } finally {
        this.saving = false;
      }
    },
    cancelEdit() {
      this.editMode = false;
      this.selectedProvinceCode = '';
      this.formData = {
        national_id: '',
        personnel_code: '',
        region_id: '',
        roles: 'VOTER'
      };
    },
    getRoleName(role) {
      const roles = {
        EXECUTIVE: 'کاربر اجرایی',
        SUPERVISOR: 'کاربر نظارت',
        VOTER: 'کاربر عادی',
        CANDIDATE: 'کاندید',
        ADMIN: 'کاربر ادمین'
      };
      return roles[role] || role || '---';
    },
    togglePass(key) {
      const s = new Set(this.revealedPasswords);
      s.has(key) ? s.delete(key) : s.add(key);
      this.revealedPasswords = s;
    },
    showToast(message, variant) {
      if (this.$bvToast) {
        this.$bvToast.toast(message, {
          title: variant === 'success' ? 'موفق' : 'پیام سیستم',
          variant,
          solid: true
        });
      } else {
        alert(message);
      }
    }
  }
}
</script>

<style scoped>
.user-access-management {
  max-width: 1280px;
  margin: 0 auto;
  padding: 24px;
}

.page-header,
.filters-card,
.region-votes-card,
.edit-card,
.user-list-card {
  background: #fff;
  border-radius: 14px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.07);
  padding: 20px;
  margin-bottom: 20px;
}

.page-header,
.edit-card-header,
.list-header,
.form-actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.page-header h2,
.edit-card h3,
.region-votes-card h3,
.user-list-card h3 {
  margin: 0 0 8px;
  font-weight: 700;
  color: #25324b;
}

.page-header p,
.edit-card-header span,
.list-header span {
  margin: 0;
  color: #6c757d;
}

.filters-card,
.edit-form {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 16px;
}
.region-votes-controls {
  display: grid;
  grid-template-columns: minmax(220px, 320px);
  gap: 16px;
  margin-bottom: 16px;
}

.region-votes-card p {
  margin: 0;
  color: #6c757d;
}

.region-votes-table {
  width: 100%;
  border-collapse: collapse;
  min-width: 620px;
}

.region-votes-table th,
.region-votes-table td {
  padding: 12px;
  border-bottom: 1px solid #eef1f5;
  text-align: right;
}

.max-votes-input {
  width: 110px;
  min-height: 38px;
  border: 1px solid #d9dee7;
  border-radius: 10px;
  padding: 6px 10px;
}
.search-box {
  grid-column: span 2;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-weight: 600;
  color: #495057;
}

button {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}


.form-group input,
.form-group select {
  min-height: 42px;
  border: 1px solid #d9dee7;
  border-radius: 10px;
  padding: 8px 12px;
  background: #fff;
}

.form-actions {
  justify-content: flex-start;
  align-self: end;
}

.users-table {
  width: 100%;
  border-collapse: collapse;
  min-width: 900px;
}

.users-table th,
.users-table td {
  padding: 12px 10px;
  border-bottom: 1px solid #eef1f5;
  text-align: right;
  vertical-align: middle;
}

.users-table th {
  background: #f8f9fb;
  color: #495057;
  font-weight: 700;
}

.role-badge {
  display: inline-flex;
  padding: 6px 10px;
  border-radius: 999px;
  background: #edf6ff;
  color: #1464a5;
  font-weight: 600;
  white-space: nowrap;
}

.state-message {
  padding: 28px;
  text-align: center;
  color: #6c757d;
  background: #f8f9fb;
  border-radius: 12px;
}

.pass-cell {
  display: flex;
  align-items: center;
  gap: 6px;
}

.box-credential {
  display: inline-block;
  font-family: monospace;
  font-size: 13px;
  background: #f0f4ff;
  color: #1a3c7a;
  border: 1px solid #c5d5f0;
  border-radius: 6px;
  padding: 3px 8px;
  letter-spacing: 0.5px;
  white-space: nowrap;
}

.box-credential.masked {
  color: #94a3b8;
  letter-spacing: 2px;
}

.box-password {
  background: #fff7ed;
  color: #92400e;
  border-color: #f0c97a;
}

.btn-reveal {
  padding: 2px 8px;
  font-size: 11px;
  border: 1px solid #c5d5f0;
  border-radius: 5px;
  background: #fff;
  color: #1a3c7a;
  cursor: pointer;
  white-space: nowrap;
  transition: background 0.15s;
}

.btn-reveal:hover {
  background: #e8f0fe;
}

.text-muted {
  color: #adb5bd;
}

/* جستجو */
.search-bar {
  position: relative;
  display: flex;
  align-items: center;
}

.search-input {
  width: 100%;
  height: 42px;
  border: 1px solid #d9dee7;
  border-radius: 10px;
  padding: 8px 40px 8px 36px;
  font-size: 0.9rem;
}

.search-input:focus {
  outline: none;
  border-color: #3f51b5;
  box-shadow: 0 0 0 3px rgba(63,81,181,0.1);
}

.search-spinner {
  position: absolute;
  left: 36px;
  font-size: 0.85rem;
}

.btn-clear-search {
  position: absolute;
  left: 10px;
  background: none;
  border: none;
  color: #94a3b8;
  font-size: 1rem;
  cursor: pointer;
  padding: 0 4px;
  line-height: 1;
}

.btn-clear-search:hover { color: #ef4444; }

/* صفحه‌بندی */
.pagination-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid #eef1f5;
}

.pg-btn {
  min-width: 36px;
  height: 36px;
  padding: 0 10px;
  border: 1px solid #d9dee7;
  border-radius: 8px;
  background: #fff;
  color: #334155;
  font-size: 0.88rem;
  cursor: pointer;
  transition: all 0.15s;
}

.pg-btn:hover:not(:disabled) {
  background: #f0f2ff;
  border-color: #3f51b5;
  color: #3f51b5;
}

.pg-btn.active {
  background: #3f51b5;
  border-color: #3f51b5;
  color: #fff;
  font-weight: 700;
}

.pg-btn:disabled {
  opacity: 0.4;
  cursor: default;
}

.pg-per-page {
  height: 36px;
  border: 1px solid #d9dee7;
  border-radius: 8px;
  padding: 0 10px;
  font-size: 0.82rem;
  color: #475569;
  cursor: pointer;
  margin-right: 8px;
}

@media (max-width: 768px) {
  .user-access-management {
    padding: 12px;
  }

  .page-header,
  .edit-card-header,
  .list-header,
  .form-actions {
    align-items: stretch;
    flex-direction: column;
  }

  .search-box {
    grid-column: span 1;
  }
}
</style>