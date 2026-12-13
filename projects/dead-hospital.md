---
layout: default
title: Dead Hospital 상세
---

<div class="project-detail-container" style="max-width: 800px; margin: 0 auto; padding: 2rem 1rem;">
  <a href="{{ '/' | relative_url }}#projects" class="btn btn-outline" style="display: inline-flex; align-items: center; gap: 0.5rem; margin-bottom: 2rem;">
    <i class="fa-solid fa-arrow-left"></i> 목록으로 돌아가기
  </a>

  <div class="project-header" style="margin-bottom: 2.5rem;">
    <div style="font-size: 0.9rem; color: var(--accent-secondary); font-weight: 600; margin-bottom: 0.5rem;">2026.09</div>
    <h1 style="font-size: 2.5rem; font-weight: 800; color: var(--text-primary); margin-bottom: 1rem;">Dead Hospital: Code Exit</h1>
    <p style="font-size: 1.15rem; color: var(--text-secondary); line-height: 1.6;">병원 배경의 서바이벌 호러 FPS. 캐릭터 클래스, 입력, 인벤토리, 모듈화된 전투 로직(UCombatComponent) 구현. 2026년 9월 28일 최종 플레이테스트 완료.</p>
    
    <div class="project-tags" style="display: flex; gap: 0.5rem; margin-top: 1rem; flex-wrap: wrap;">
      <span>Unreal Engine 5.4</span>
      <span>C++</span>
      <span>Horror FPS</span>
      <span>Survival</span>
    </div>
  </div>

  <!-- 영상 또는 GIF 자리 -->
  <div style="background: var(--bg-card); border: 1px dashed var(--border-color); border-radius: 16px; height: 360px; display: flex; flex-direction: column; align-items: center; justify-content: center; margin-bottom: 3rem; color: var(--text-muted);">
    <i class="fa-solid fa-film" style="font-size: 3rem; margin-bottom: 1rem;"></i>
    <p style="margin: 0; font-weight: 600;">게임 플레이 영상 또는 GIF 영역</p>
    <p style="font-size: 0.85rem; margin-top: 0.3rem;">(추후 등록 예정)</p>
  </div>

  <!-- 맡은 역할 -->
  <div style="margin-bottom: 3rem;">
    <h2 style="font-size: 1.5rem; color: var(--text-primary); border-bottom: 1px solid var(--border-color); padding-bottom: 0.75rem; margin-bottom: 1.25rem;">
      <i class="fa-solid fa-user-gear text-gradient-icon"></i> 맡은 역할
    </h2>
    <p style="font-size: 1.05rem; color: var(--text-secondary); line-height: 1.7; background: var(--bg-card); padding: 1.25rem; border-radius: 12px; border: 1px solid var(--border-color);">
      (작성 예정) C++ 코어 로직 담당, 에셋 관리 및 마일스톤 일정 조율
    </p>
  </div>

  <!-- 구현한 것 -->
  <div style="margin-bottom: 3rem;">
    <h2 style="font-size: 1.5rem; color: var(--text-primary); border-bottom: 1px solid var(--border-color); padding-bottom: 0.75rem; margin-bottom: 1.25rem;">
      <i class="fa-solid fa-code text-gradient-icon"></i> 구현한 것
    </h2>
    <ul style="display: flex; flex-direction: column; gap: 1rem; padding-left: 1.25rem; color: var(--text-secondary); line-height: 1.6; font-size: 1.05rem;">
      <li><strong>캐릭터 클래스</strong>: ASpartaCharacter 구현 및 입력 바인딩</li>
      <li><strong>인벤토리 시스템</strong>: 아이템 관리 및 장착 시스템 구축</li>
      <li><strong>전투 시스템</strong>: 모듈화된 전투 로직(UCombatComponent) 및 전술 권총 M12-옵서버 구현</li>
      <li><strong>최적화 및 일정</strong>: 무료 리소스 활용 최적화 및 최종 플레이테스트 완료 (2026.09.28)</li>
    </ul>
  </div>

  <!-- 겪은 문제와 해결 -->
  <div style="margin-bottom: 3rem;">
    <h2 style="font-size: 1.5rem; color: var(--text-primary); border-bottom: 1px solid var(--border-color); padding-bottom: 0.75rem; margin-bottom: 1.25rem;">
      <i class="fa-solid fa-triangle-exclamation text-gradient-icon"></i> 겪은 문제와 해결
    </h2>
    
    <div style="display: flex; flex-direction: column; gap: 1.5rem;">
      <!-- 문제 1 (예시) -->
      <div style="background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; padding: 1.5rem;">
        <h3 style="color: var(--accent-secondary); margin-top: 0; margin-bottom: 0.75rem; font-size: 1.15rem;">추후 작성 예정</h3>
        <p style="margin: 0 0 0.5rem 0; color: var(--text-primary);"><strong>원인:</strong> -</p>
        <p style="margin: 0; color: var(--text-secondary);"><strong>해결:</strong> -</p>
      </div>
    </div>
  </div>

  <!-- 링크 모음 -->
  <div style="display: flex; gap: 1rem; margin-bottom: 3rem; justify-content: center;">
    <a href="https://github.com/NBcampUnrealTrack/10th-Team11-CH3-Project" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
      <i class="fa-brands fa-github"></i> GitHub Repository
    </a>
    <a href="https://velog.io/@codnjs623/TIL63-ktcyg9ka" target="_blank" rel="noopener noreferrer" class="btn btn-outline" style="color: var(--accent-secondary); border-color: var(--accent-secondary);">
      <i class="fa-solid fa-blog"></i> TIL 회고 글 보기
    </a>
  </div>
</div>
