<script setup>
import { computed, ref, watch } from 'vue'

const games = [
  { id: 1, name: '东方麻将', category: '棋牌主题', icon: '🀄', color: 'red', desc: '东方风格的趣味数字小游戏' },
  { id: 2, name: '幸运丛林', category: '冒险主题', icon: '🐯', color: 'gold', desc: '丛林主题的虚拟积分小游戏' },
  { id: 3, name: '星际宝藏', category: '奇幻主题', icon: '🚀', color: 'blue', desc: '探索星际，收集虚拟奖励' },
  { id: 4, name: '甜蜜派对', category: '休闲主题', icon: '🍬', color: 'pink', desc: '轻松有趣的休闲小游戏' },
  { id: 5, name: '海洋奇遇', category: '冒险主题', icon: '🐬', color: 'cyan', desc: '海底世界主题小游戏' },
  { id: 6, name: '龙之宝库', category: '奇幻主题', icon: '🐉', color: 'purple', desc: '奇幻主题的积分体验' },
]
const categories = ['全部游戏', '棋牌主题', '冒险主题', '奇幻主题', '休闲主题']
const category = ref('全部游戏')
const search = ref('')
const credits = ref(Number(localStorage.getItem('pgdemo_credits') || 10000))
const history = ref(JSON.parse(localStorage.getItem('pgdemo_history') || '[]'))
const username = ref(localStorage.getItem('pgdemo_user') || '')
const loginName = ref('')
const showLogin = ref(false)
const selected = ref(null)
const result = ref('')
const busy = ref(false)
const wager = ref(100)

const filtered = computed(() => games.filter(g =>
  (category.value === '全部游戏' || g.category === category.value) &&
  (g.name.includes(search.value.trim()) || g.desc.includes(search.value.trim()))
))
watch(credits, v => localStorage.setItem('pgdemo_credits', String(v)))
watch(history, v => localStorage.setItem('pgdemo_history', JSON.stringify(v)), { deep: true })

function login() {
  const name = loginName.value.trim()
  if (!name) return
  username.value = name.slice(0, 16)
  localStorage.setItem('pgdemo_user', username.value)
  showLogin.value = false
}
function logout() {
  username.value = ''
  localStorage.removeItem('pgdemo_user')
}
function play(game) {
  if (!username.value) { showLogin.value = true; return }
  selected.value = game
  result.value = ''
  wager.value = 100
}
function spin() {
  if (busy.value || !selected.value) return
  if (wager.value < 10 || wager.value > 1000 || wager.value > credits.value) {
    result.value = '积分不足或体验额度超出范围'
    return
  }
  busy.value = true
  credits.value -= wager.value
  window.setTimeout(() => {
    const win = Math.random() < 0.45
    const prize = win ? wager.value * 2 : 0
    credits.value += prize
    result.value = win ? `体验结果：获得 ${prize.toLocaleString()} 积分` : `体验结果：本轮未获得积分`
    history.value.unshift({ id: Date.now(), game: selected.value.name, change: prize - wager.value, time: new Date().toLocaleString() })
    history.value = history.value.slice(0, 12)
    busy.value = false
  }, 650)
}
function resetDemo() {
  credits.value = 10000
  history.value = []
  localStorage.removeItem('pgdemo_history')
}
</script>

<template>
  <div class="shell">
    <header class="topbar">
      <a class="brand" href="#"><span class="brand-mark">P</span><span>PG<span class="accent">SOFT</span><small>DEMO PLATFORM</small></span></a>
      <nav><a href="#games">游戏大厅</a><a href="#about">平台说明</a></nav>
      <div class="account">
        <div class="credit"><span>虚拟积分</span><b>{{ credits.toLocaleString() }}</b></div>
        <button v-if="!username" class="primary small" @click="showLogin=true">演示登录</button>
        <button v-else class="ghost small" @click="logout">{{ username }} · 退出</button>
      </div>
    </header>

    <main>
      <section class="hero">
        <div class="hero-copy">
          <div class="eyebrow"><i></i> VIRTUAL PLAYGROUND</div>
          <h1>开启你的<br><span>趣味游戏之旅</span></h1>
          <p>一个仅供体验的虚拟积分演示大厅。无需充值，不涉及真钱投注或现金奖励。</p>
          <a class="primary hero-btn" href="#games">探索游戏 <span>↗</span></a>
          <div class="hero-stats"><div><b>06</b><span>演示游戏</span></div><div><b>10K</b><span>初始积分</span></div><div><b>100%</b><span>虚拟体验</span></div></div>
        </div>
        <div class="hero-art">
          <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
          <div class="orb orb-main">🎮</div><div class="orb orb-a">✨</div><div class="orb orb-b">🪙</div><div class="orb orb-c">🎯</div>
          <div class="art-label">PLAY FOR FUN<br><b>DEMO ONLY</b></div>
        </div>
      </section>

      <section id="games" class="games-section">
        <div class="section-head"><div><div class="eyebrow">GAME LIBRARY</div><h2>游戏大厅</h2><p>选择一款游戏，开始虚拟积分体验</p></div>
          <label class="search"><span>⌕</span><input v-model="search" placeholder="搜索游戏..." /></label>
        </div>
        <div class="filters"><button v-for="c in categories" :key="c" :class="{active:category===c}" @click="category=c">{{ c }}</button></div>
        <div class="game-grid">
          <article v-for="game in filtered" :key="game.id" class="game-card">
            <div class="game-art" :class="game.color"><span class="game-icon">{{ game.icon }}</span><span class="art-tag">DEMO GAME</span><span class="art-glow"></span></div>
            <div class="game-info"><div><h3>{{ game.name }}</h3><p>{{ game.desc }}</p></div><button class="play-btn" @click="play(game)">体验 <span>→</span></button></div>
            <div class="game-meta"><span>{{ game.category }}</span><span>虚拟积分模式</span></div>
          </article>
        </div>
        <div v-if="!filtered.length" class="empty">没有找到匹配的游戏。</div>
      </section>

      <section id="about" class="notice"><div class="notice-icon">ⓘ</div><div><b>演示平台说明</b><p>本网站是独立制作的前端演示项目，游戏名称、图标及玩法均为示例，不代表与 PG Soft 存在合作或官方授权关系。积分仅保存在当前浏览器，不可购买、兑换或提现。</p></div><button class="ghost" @click="resetDemo">重置演示数据</button></section>
    </main>
    <footer><span>© 2026 PGSoft Demo</span><span>仅供学习与软件演示 · 无真钱交易</span></footer>

    <div v-if="showLogin" class="overlay" @click.self="showLogin=false"><div class="modal"><button class="close" @click="showLogin=false">×</button><div class="modal-icon">👤</div><h2>演示账号登录</h2><p>输入任意昵称即可开始体验</p><input v-model="loginName" maxlength="16" placeholder="请输入昵称" @keyup.enter="login"/><button class="primary full" @click="login">进入演示大厅</button></div></div>

    <div v-if="selected" class="overlay" @click.self="selected=null"><div class="modal game-modal"><button class="close" @click="selected=null">×</button><div class="modal-icon">{{ selected.icon }}</div><div class="eyebrow">VIRTUAL GAME SESSION</div><h2>{{ selected.name }}</h2><p>本轮仅为随机结果演示，不连接任何第三方游戏服务。</p><div class="balance-box"><span>当前虚拟积分</span><b>{{ credits.toLocaleString() }}</b></div><label class="field-label">体验积分（10–1,000）</label><input type="number" min="10" max="1000" step="10" v-model.number="wager"/><button class="primary full" :disabled="busy" @click="spin">{{ busy ? '体验中...' : '开始体验' }}</button><div v-if="result" class="result">{{ result }}</div></div></div>
  </div>
</template>
