---
layout: default
title: Home
---

<section class="hero">
  <div class="hero-wrapper">
    <div class="hero-content">
      <div class="status-badge">
        <span class="pulse-dot"></span>
        <span class="status-text">Available for New Opportunities</span>
      </div>
      <p class="hero-point">GOOD CODE IS WORTH MORE THAN GOOD DOCUMENTATION.</p>
      <h1 class="hero-title">이채원</h1>
      <p class="hero-desc">복잡한 문제를 마주하고 그 원리를 깊이 있게 파고들어 해결하는 과정을 즐깁니다.<br>
  단순히 기능을 구현하는 것을 넘어, '왜 이 기술을 써야 하는가'를 끊임없이 질문하며 최적의 로직을 탐구합니다.<br>
  매일의 학습 기록(TIL)을 거름 삼아, 어제보다 더 효율적이고 깔끔한 코드를 작성하는 엔지니어로 성장하고 있습니다.</p>
      <div class="social-links">
        <a href="https://github.com/codnjs10207" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
          <i class="fa-brands fa-github"></i> GitHub
        </a>
        <a href="#contact" class="btn btn-outline">
          <i class="fa-solid fa-envelope"></i> Contact
        </a>
      </div>
    </div>
    <div class="hero-image">
      <img src="{{ '/assets/images/profile.jpg' | relative_url }}" alt="이채원 프로필 사진">
    </div>
  </div>
</section>

<section class="tech-stack-section">
  <h2 class="section-title"><i class="fa-solid fa-layer-group text-gradient-icon"></i> Tech Stack</h2>
  <div class="tech-grid">
    <div class="tech-card">
      <div class="tech-icon"><i class="fa-solid fa-gamepad"></i></div>
      <h3>Game Client</h3>
      <p class="tech-card-desc">Building gameplay and UI with Unreal Engine.</p>
      <div class="skills-pills">
        <span>Unreal Engine 5</span>
        <span>C++</span>
        <span>Blueprint</span>
        <span>UMG</span>
        <span>Enhanced Input</span>
      </div>
    </div>
    
    <div class="tech-card">
      <div class="tech-icon"><i class="fa-solid fa-network-wired"></i></div>
      <h3>Multiplayer & Server</h3>
      <p class="tech-card-desc">Designing server-authoritative multiplayer games.</p>
      <div class="skills-pills">
        <span>Replication</span>
        <span>RPC</span>
        <span>Listen Server</span>
        <span>Session</span>
        <span>Game AI</span>
      </div>
    </div>
    
    <div class="tech-card">
      <div class="tech-icon"><i class="fa-solid fa-screwdriver-wrench"></i></div>
      <h3>Tools & Workflow</h3>
      <p class="tech-card-desc">Managing code, schedules, and documentation.</p>
      <div class="skills-pills">
        <span>Git & GitHub</span>
        <span>Visual Studio</span>
        <span>Figma</span>
        <span>Notion</span>
        <span>Velog</span>
      </div>
    </div>
  </div>
</section>

<section id="projects" class="recent-projects-section">
  <div class="section-header">
    <div>
      <h2 class="section-title"><i class="fa-solid fa-laptop-code text-gradient-icon"></i> 프로젝트</h2>
      <p style="color: var(--text-muted); font-size: 0.95rem; margin: -1rem 0 0 0;">개인 & 교육 프로젝트</p>
    </div>
    <a href="https://github.com/codnjs10207" target="_blank" rel="noopener noreferrer" class="view-all-link">View All <i class="fa-solid fa-arrow-right"></i></a>
  </div>
  <div class="project-grid">
    <!-- Project 1: GrowUp -->
    <div class="project-card" onclick="window.open('https://github.com/NBcampUnrealTrack/10th-Team6-CH4-Project', '_blank')" style="cursor: pointer;">
      <div class="project-card-image" style="background-image: url('{{ '/assets/images/growup.png' | relative_url }}'); background-size: cover; background-position: center;">
        <span style="position: absolute; top: 12px; right: 12px; background: rgba(0,0,0,0.4); padding: 4px 10px; border-radius: 6px; font-size: 0.75rem; color: #fff; backdrop-filter: blur(4px);">2026.10 - 2026.11</span>
      </div>
      <div class="project-card-content">
        <div class="project-tags">
          <span>멀티플레이</span>
        </div>
        <h3 class="project-title">GrowUp</h3>
        <p class="project-desc">숫자 야구 모티브의 멀티플레이 대전 게임. 팀별 상대로 처치하고 상대 금고 비밀번호를 맞히는 게임 모드 및 서버/로비 로직 개발.</p>
        <div class="project-links" onclick="event.stopPropagation();">
          <a href="https://github.com/NBcampUnrealTrack/10th-Team6-CH4-Project" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-github"></i> GitHub</a>
          <a href="https://velog.io/@codnjs623/TIL93" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-blog"></i> 회고</a>
        </div>
      </div>
    </div>

    <!-- Project 2: Dead Hospital: Code Exit -->
    <div class="project-card" onclick="window.open('https://github.com/NBcampUnrealTrack/10th-Team11-CH3-Project', '_blank')" style="cursor: pointer;">
      <div class="project-card-image" style="background-image: url('{{ '/assets/images/deadhospital.png' | relative_url }}'); background-size: cover; background-position: center;">
        <span style="position: absolute; top: 12px; right: 12px; background: rgba(0,0,0,0.4); padding: 4px 10px; border-radius: 6px; font-size: 0.75rem; color: #fff; backdrop-filter: blur(4px);">2026.09</span>
      </div>
      <div class="project-card-content">
        <div class="project-tags">
          <span>게임 클라이언트</span>
        </div>
        <h3 class="project-title">Dead Hospital: Code Exit</h3>
        <p class="project-desc">병원 배경의 서바이벌 호러 FPS. 캐릭터 클래스, 입력, 인벤토리, 모듈화된 전투 로직(UCombatComponent) 구현.</p>
        <div class="project-links" onclick="event.stopPropagation();">
          <a href="https://github.com/NBcampUnrealTrack/10th-Team11-CH3-Project" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-github"></i> GitHub</a>
          <a href="https://velog.io/@codnjs623/TIL63-ktcyg9ka" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-blog"></i> TIL</a>
        </div>
      </div>
    </div>

    <!-- Project 3: Meowfia -->
    <div class="project-card" onclick="window.open('https://github.com/codnjs10207', '_blank')" style="cursor: pointer;">
      <div class="project-card-image" style="background-image: linear-gradient(135deg, #312e81 0%, #8b5cf6 100%);">
        <span style="position: absolute; top: 12px; right: 12px; background: rgba(0,0,0,0.4); padding: 4px 10px; border-radius: 6px; font-size: 0.75rem; color: #fff; backdrop-filter: blur(4px);">2026.12 - 진행 중</span>
        <div class="project-icon"><i class="fa-solid fa-cat"></i></div>
      </div>
      <div class="project-card-content">
        <div class="project-tags">
          <span>멀티플레이</span>
        </div>
        <h3 class="project-title">Meowfia</h3>
        <p class="project-desc">고양이 마피아 콘셉트의 멀티플레이 게임 프로젝트. 핵심 게임 시스템 및 네트워크 로직 개발 중.</p>
        <div class="project-links" onclick="event.stopPropagation();">
          <a href="https://github.com/codnjs10207" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-github"></i> GitHub</a>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="til" class="latest-til-section">
  <div class="section-header">
    <h2 class="section-title"><i class="fa-solid fa-book-open text-gradient-icon"></i> Latest TIL</h2>
    <a href="https://velog.io/@codnjs623/posts" target="_blank" rel="noopener noreferrer" class="view-all-link">모든 글 보기 <i class="fa-solid fa-arrow-up-right-from-square"></i></a>
  </div>
  
  <div id="velog-posts" class="til-card-grid">
    <!-- 로딩 상태 표시 -->
    <p style="grid-column: 1/-1; text-align: center; color: var(--text-muted); padding: 2rem;">최신 글을 불러오는 중입니다...</p>
  </div>
</section>

<script>
document.addEventListener('DOMContentLoaded', function() {
  const rssUrl = 'https://api.rss2json.com/v1/api.json?rss_url=https://rss.blog.naver.com/codnjs10207.xml'; // 벨로그는 RSS 지원이 변동적일 수 있어 rss2json을 활용하거나, 이채원님의 벨로그 주소를 직접 타겟팅합니다.
  // 벨로그 공식 RSS: https://v2.rss2json.com/v1/api.json?rss_url=https://v2.velog.io/rss/@codnjs623
  const velogRss = 'https://api.rss2json.com/v1/api.json?rss_url=https://v2.velog.io/rss/@codnjs623';

  fetch(velogRss)
    .then(response => response.json())
    .then(data => {
      if (data.status === 'ok') {
        const postsContainer = document.getElementById('velog-posts');
        postsContainer.innerHTML = '';
        
        // 최근 2개만 추출
        const items = data.items.slice(0, 2);
        
        items.forEach(item => {
          // 날짜 포맷 (YYYY.MM.DD)
          const pubDate = new Date(item.pubDate);
          const formattedDate = `${pubDate.getFullYear()}.${(pubDate.getMonth() + 1).toString().padStart(2, '0')}.${pubDate.getDate().toString().padStart(2, '0')}`;
          
          // 설명 요약 (HTML 태그 제거)
          const tempDiv = document.createElement('div');
          tempDiv.innerHTML = item.description;
          const summary = tempDiv.textContent.substring(0, 150) + '...';

          const card = `
            <div class="til-post-card">
              <div class="til-post-content">
                <div class="til-post-meta">
                  <span class="til-post-category"><i class="fa-solid fa-tag"></i> Velog</span>
                  <span class="til-post-date">${formattedDate}</span>
                </div>
                <h3 class="til-post-title">${item.title}</h3>
                <p class="til-post-summary">${summary}</p>
              </div>
              <div class="til-post-footer">
                <a href="${item.link}" target="_blank" rel="noopener noreferrer" class="til-read-btn">
                  글 읽기 <i class="fa-solid fa-arrow-right"></i>
                </a>
              </div>
            </div>
          `;
          postsContainer.innerHTML += card;
        });
      }
    })
    .catch(error => {
      console.error('Error fetching Velog posts:', error);
      document.getElementById('velog-posts').innerHTML = '<p style="grid-column: 1/-1; text-align: center; color: var(--text-muted);">글을 불러오지 못했습니다. <a href="https://velog.io/@codnjs623" target="_blank">여기</a>서 직접 확인해 보세요.</p>';
    });
});
</script>

<section id="contact" class="contact-section">
  <div class="section-header">
    <h2 class="section-title"><i class="fa-solid fa-envelope text-gradient-icon"></i> Contact</h2>
  </div>
  <form id="contact-form" action="https://formspree.io/f/maejoqoe" method="POST" class="contact-form">
    <div class="form-group">
      <input type="text" name="name" placeholder="이름" required>
    </div>
    <div class="form-group">
      <input type="email" name="email" placeholder="이메일" required>
    </div>
    <div class="form-group">
      <textarea name="message" placeholder="내용" rows="5" required></textarea>
    </div>
    <button type="submit" class="btn btn-primary">전송하기</button>
  </form>
  <div id="form-message" style="margin-top: 1rem; text-align: center; font-weight: 600;"></div>
</section>

<script>
  const contactForm = document.getElementById('contact-form');
  const formMessage = document.getElementById('form-message');
  
  contactForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    const response = await fetch(contactForm.action, {
      method: contactForm.method,
      body: new FormData(contactForm),
      headers: { 'Accept': 'application/json' }
    });
    if (response.ok) {
      formMessage.textContent = '보내졌습니다. 감사합니다.';
      formMessage.style.color = '#38bdf8';
      contactForm.reset();
    } else {
      formMessage.textContent = '전송에 실패했습니다. 다시 시도해주세요.';
      formMessage.style.color = '#f43f5e';
    }
  });
</script>
