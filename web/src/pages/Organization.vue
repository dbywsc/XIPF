<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { getOrganization, getPlayersRatings, getSchoolsRatings, getContestTeamRatings, getOrganizations, type PlayerRating, type SchoolRating } from '@/lib/api'
import { ratingColor } from '@/lib/colors'

const route = useRoute(); const router = useRouter()
const data = ref<any>(null); const members = ref<any[]>([]); const loading = ref(true)
const sr = ref<number|null>(null); const sn = ref(0)
const activeTab = ref<'players'|'records'>('players')
const records = ref<any[]>([]); const recordsLoading = ref(false)
const playerSearch = ref('')

const fd = (d: number|null) => d===null||d===undefined?'-':(d>0?'+':'')+d.toFixed(0)

const filteredMembers = computed(() => {
  if (!playerSearch.value.trim()) return members.value
  const q = playerSearch.value.trim().toLowerCase()
  return members.value.filter(m => m.name.toLowerCase().includes(q))
})

onMounted(async () => {
  try {
    let orgId = route.params.id as string
    // Old-style name-based URLs (e.g. /org/向阳信奥): resolve the canonical id
    if (!/^[a-zA-Z0-9-_]+$/.test(orgId)) {
      try {
        const allOrgs = await getOrganizations()
        const hit = allOrgs.find((o: any) => o.name === orgId)
        if (hit) {
          router.replace(`/org/${hit.id}`)
          orgId = hit.id
        }
      } catch {}
    }
    // Check English-to-Chinese name mapping
    if (/^[a-zA-Z]/.test(orgId)) {
      try {
        const resp = await fetch(import.meta.env.BASE_URL + 'data/org_name_map.json')
        const nameMap: Record<string, string> = await resp.json()
        // Get the org data first to check its name
        const od = await getOrganization(orgId)
        const mappedName = nameMap[od.name.trim()]
        if (mappedName) {
          const allOrgs = await getOrganizations()
          const zhOrg = allOrgs.find((o: any) => o.name.trim() === mappedName)
          if (zhOrg) {
            router.replace(`/org/${zhOrg.id}`)
            return
          }
        }
      } catch {}
    }
    const [od, pr, rt] = await Promise.all([
      getOrganization(orgId),
      getPlayersRatings().catch(() => [] as PlayerRating[]),
      getSchoolsRatings().catch(() => [] as SchoolRating[]),
    ])
    data.value = od
    const s = rt.find((x: SchoolRating) => x.name === od.name)
    sr.value = s?.rating ?? null
    sn.value = s?.contests ?? 0
    // All members (incl. 打星/unofficial), ratings merged from the rated players list
    const rmap = new Map<string, PlayerRating>()
    for (const p of pr) rmap.set(p.id, p)
    members.value = (od.members || [])
      .map((m: any) => ({
        id: m.id,
        name: m.name,
        org: od.name,
        rating: rmap.get(m.id)?.rating ?? null,
        contests: m.record_count ?? 0,
      }))
      .sort((a: any, b: any) => (b.rating ?? -Infinity) - (a.rating ?? -Infinity))
  } catch { data.value = null }
  loading.value = false
})

async function loadRecords() {
  if (records.value.length > 0) return
  recordsLoading.value = true
  try {
    const rawRecords = (data.value?.records || []) as any[]
    const ids = [...new Set(rawRecords.map((r: any) => r.contest_id))]
    const ratingsMap = new Map<string, any>()
    await Promise.all(ids.map(async id => {
      try { ratingsMap.set(id, await getContestTeamRatings(id)) } catch {}
    }))
    records.value = rawRecords.map((rec: any) => {
      const cr = ratingsMap.get(rec.contest_id)
      const td = cr?.teams?.[rec.team_index]
      return { ...rec, ratingDelta: td?.avgDelta ?? null }
    })
  } catch {}
  recordsLoading.value = false
}

function switchTab(t: 'players'|'records') {
  activeTab.value = t
  if (t === 'records') loadRecords()
}
</script>

<template>
<div v-if="loading" class="empty">加载中...</div>
<div v-else-if="!data" class="empty">学校不存在</div>
<div v-else style="max-width:900px;margin:0 auto">
  <button class="back" @click="router.back()">← 返回</button>

  <!-- Header Card -->
  <div class="card" style="padding:24px 28px;margin-bottom:28px">
    <h1 style="font-size:24px;font-weight:700;letter-spacing:-.3px">{{ data.name }}</h1>
    <div v-if="sr!==null" style="display:flex;align-items:baseline;gap:8px;margin-top:10px">
      <span style="font-size:10px;font-weight:600;color:var(--fg3);text-transform:uppercase;letter-spacing:.5px">Rating</span>
      <span style="font-size:34px;font-weight:700;line-height:1">
        <template v-if="sr >= 3000"><span style="color:var(--fg)">{{ sr.toFixed(0)[0] }}</span><span :style="{color:ratingColor(sr)}">{{ sr.toFixed(0).slice(1) }}</span></template>
        <span v-else :style="{color:ratingColor(sr)}">{{ sr.toFixed(0) }}</span>
      </span>
      <span class="muted" style="font-size:13.5px">{{ sn }} 场</span>
    </div>
  </div>

  <!-- Stats Card -->
  <div class="card" style="padding:0;margin-bottom:24px">
    <div class="sec-head"><h2>获奖统计</h2></div>
    <div style="display:flex;gap:32px;padding:2px 20px 20px;flex-wrap:wrap">
      <div v-for="it in [{l:'冠军',k:'champion_冠军',c:'#ef4444'},{l:'亚军',k:'champion_亚军',c:'#3b82f6'},{l:'季军',k:'champion_季军',c:'#fb923c'},{l:'金奖',k:'gold',c:'var(--gold)'},{l:'银奖',k:'silver',c:'var(--silver)'},{l:'铜奖',k:'bronze',c:'var(--bronze)'},{l:'总参赛',k:'count',c:'var(--fg)'}]" :key="it.k" style="text-align:center">
        <div style="font-size:26px;font-weight:700;line-height:1.1" :style="{color:it.c}">{{ data.stats?.[it.k]||0 }}</div>
        <div style="font-size:11.5px;color:var(--fg3);margin-top:3px">{{ it.l }}</div>
      </div>
    </div>
  </div>

  <!-- Tabs -->
  <div class="tabs" style="margin-bottom:18px">
    <button :class="{tab:true, active:activeTab==='players'}" @click="switchTab('players')">选手列表</button>
    <button :class="{tab:true, active:activeTab==='records'}" @click="switchTab('records')">比赛记录</button>
  </div>

  <!-- Players Tab -->
  <div v-if="activeTab==='players' && members.length" class="card">
    <div class="sec-head"><h2>选手 ({{ members.length }})</h2></div>
    <div style="padding:0 18px 8px">
      <div class="srch" style="max-width:260px">
        <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>
        <input v-model="playerSearch" placeholder="搜索选手姓名..." />
      </div>
    </div>
    <table class="tbl">
      <thead><tr><th>姓名</th><th class="rt" style="width:92px">Rating</th><th class="rt" style="width:54px">场次</th></tr></thead>
      <tbody><tr v-for="m in filteredMembers" :key="m.id" class="clickable row-anim" :style="{animationDelay:`${filteredMembers.indexOf(m)*25}ms`}" @click="router.push(`/contestant/${m.id}`)">
        <td style="font-weight:600;font-size:14px">{{ m.name }}</td>
        <td class="tnum rt">
          <template v-if="m.rating === null"><span class="faint">-</span></template>
          <template v-else-if="m.rating >= 3000">
            <span style="font-weight:650;color:var(--fg)">{{ m.rating.toFixed(0)[0] }}</span><span :style="{color:ratingColor(m.rating),fontWeight:650}">{{ m.rating.toFixed(0).slice(1) }}</span>
          </template>
          <span v-else :style="{color:ratingColor(m.rating),fontWeight:650}">{{ m.rating.toFixed(0) }}</span>
        </td>
        <td class="tnum rt muted">{{ m.contests }}</td>
      </tr></tbody>
    </table>
  </div>

  <!-- Records Tab -->
  <div v-if="activeTab==='records'">
    <div v-if="recordsLoading" class="empty">加载中...</div>
    <div v-else-if="!records.length" class="empty">暂无比赛记录</div>
    <div v-else class="card">
      <table class="tbl" style="table-layout:fixed">
        <thead><tr><th style="width:90px">日期</th><th>比赛</th><th style="width:120px">队伍</th><th class="rt" style="width:80px">排名</th><th class="rt" style="width:90px">Rating</th></tr></thead>
        <tbody><tr v-for="rec in records" :key="rec.contest_id">
          <td class="tnum muted" style="font-size:13px;width:90px;white-space:nowrap">{{ rec.date }}</td>
          <td><router-link :to="`/contest/${rec.contest_id}`" style="color:var(--accent);font-size:13.5px;display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap">{{ rec.contest_title }}</router-link></td>
          <td style="width:120px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-size:13px;color:var(--fg3)">{{ rec.team_name || '-' }}<span v-if="rec.official === false" style="margin-left:4px;font-size:10px;padding:1px 5px;border-radius:99px;border:1px solid var(--line3);color:var(--fg4)">打星</span></td>
          <td class="tnum rt" style="font-size:13px;width:80px">
            <span v-if="rec.rank">{{ rec.rank }}<span class="faint" style="margin:0 1px">/</span>{{ rec.total_orgs }}</span>
            <span v-else class="faint">-</span>
          </td>
          <td class="tnum rt" style="width:90px">
            <span v-if="rec.ratingDelta !== null" class="delta" :class="rec.ratingDelta>0?'d-up':rec.ratingDelta<0?'d-down':''" style="font-size:13px">{{ fd(rec.ratingDelta) }}</span>
            <span v-else class="faint">-</span>
          </td>
        </tr></tbody>
      </table>
    </div>
  </div>
</div>
</template>

<style scoped>
@media(max-width:480px){
  .tbl thead th:nth-child(3),.tbl tbody td:nth-child(3),
  .tbl thead th:nth-child(4),.tbl tbody td:nth-child(4),
  .tbl thead th:nth-child(5),.tbl tbody td:nth-child(5){display:none}
}
</style>
