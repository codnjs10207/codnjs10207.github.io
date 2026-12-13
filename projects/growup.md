---
layout: default
title: GrowUp 상세
---

<div class="project-detail-container" style="max-width: 800px; margin: 0 auto; padding: 2rem 1rem;">
  <a href="{{ '/' | relative_url }}#projects" class="btn btn-outline" style="display: inline-flex; align-items: center; gap: 0.5rem; margin-bottom: 2rem;">
    <i class="fa-solid fa-arrow-left"></i> 목록으로 돌아가기
  </a>

  <div class="project-header" style="margin-bottom: 2.5rem;">
    <div style="font-size: 0.9rem; color: var(--accent-secondary); font-weight: 600; margin-bottom: 0.5rem;">2026.10 - 2026.11</div>
    <h1 style="font-size: 2.5rem; font-weight: 800; color: var(--text-primary); margin-bottom: 1rem;">GrowUp</h1>
    <p style="font-size: 1.15rem; color: var(--text-secondary); line-height: 1.6;">숫자 야구 모티브의 멀티플레이 대전 게임. 팀별로 상대를 처치하고 상대 금고 비밀번호를 맞히는 게임 모드 및 서버/로비 로직 개발.</p>
    
    <div class="project-tags" style="display: flex; gap: 0.5rem; margin-top: 1rem; flex-wrap: wrap;">
      <span>Unreal Engine 5.8</span>
      <span>C++</span>
      <span>리슨 서버</span>
      <span>멀티플레이</span>
      <span>Steam</span>
    </div>
  </div>

  <!-- 썸네일 이미지 영역 -->
  <div style="width: 100%; aspect-ratio: 16 / 9; border-radius: 16px; overflow: hidden; margin-bottom: 3rem; border: 1px solid var(--border-color); box-shadow: var(--shadow-md);">
    <img src="{{ '/assets/images/growup.png' | relative_url }}" alt="GrowUp" style="width: 100%; height: 100%; object-fit: cover;">
  </div>

  <!-- 게임 플레이 영상 또는 GIF 영역 -->
  <div style="width: 100%; aspect-ratio: 16 / 9; border-radius: 16px; overflow: hidden; margin-bottom: 3rem; border: 1px solid var(--border-color); background: var(--bg-card); display: flex; align-items: center; justify-content: center; flex-direction: column; position: relative;" data-video="https://www.youtube.com/embed/dQw4w9WgXcQ">
    <div style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); z-index: 1; pointer-events: none;"></div>
    <i class="fa-solid fa-play-circle" style="font-size: 3rem; color: #fff; margin-bottom: 1rem; cursor: pointer;" onclick="window.open('https://www.youtube.com/embed/dQw4w9WgXcQ', '_blank')"></i>
    <p style="margin: 0; font-size: 1.1rem; font-weight: 600; color: var(--text-primary);">게임 플레이 영상 (임시)</p>
    <p style="margin: 0.5rem 0 0 0; font-size: 0.9rem; color: var(--text-secondary);">실제 플레이 영상이 여기에 표시됩니다</p>
  </div>

  <!-- 맡은 역할 -->
  <div style="margin-bottom: 3rem;">
    <h2 style="font-size: 1.5rem; color: var(--text-primary); border-bottom: 1px solid var(--border-color); padding-bottom: 0.75rem; margin-bottom: 1.25rem;">
      <i class="fa-solid fa-user-gear text-gradient-icon"></i> 맡은 역할
    </h2>
    <p style="font-size: 1.05rem; color: var(--text-secondary); line-height: 1.7; background: var(--bg-card); padding: 1.25rem; border-radius: 12px; border: 1px solid var(--border-color);">
      부팀장, 깃마스터. 게임 모드와 규칙, 방 만들기와 참가 세션, 로비와 대기실 담당
    </p>
  </div>

  <!-- 구현한 것 -->
  <div style="margin-bottom: 3rem;">
    <h2 style="font-size: 1.5rem; color: var(--text-primary); border-bottom: 1px solid var(--border-color); padding-bottom: 0.75rem; margin-bottom: 1.25rem;">
      <i class="fa-solid fa-code text-gradient-icon"></i> 구현한 것
    </h2>
    <ul style="display: flex; flex-direction: column; gap: 1rem; padding-left: 1.25rem; color: var(--text-secondary); line-height: 1.6; font-size: 1.05rem;">
      <li><strong>단계 전환</strong>: 준비, 플레이, 재준비, 결과 단계의 흐름 제어</li>
      <li><strong>금고 및 탈락 시스템</strong>: 금고 체력과 팀 탈락 판정을 서버에서 엄격히 처리</li>
      <li><strong>로비 및 대기실</strong>: 대기실에서 동상을 때려 팀을 고르고 준비하는 상호작용 방식 구현</li>
      <li><strong>리스폰</strong>: 리스폰 위치 선택 시스템 구축</li>
      <li><strong>협업 관리</strong>: 깃마스터로서 브랜치 이름 규칙, 커밋 컨벤션, PR 승인 규칙 정립 및 관리</li>
    </ul>
  </div>

  <!-- 겪은 문제와 해결 -->
  <div style="margin-bottom: 3rem;">
    <h2 style="font-size: 1.5rem; color: var(--text-primary); border-bottom: 1px solid var(--border-color); padding-bottom: 0.75rem; margin-bottom: 1.25rem;">
      <i class="fa-solid fa-triangle-exclamation text-gradient-icon"></i> 겪은 문제와 해결
    </h2>
    
    <div style="display: flex; flex-direction: column; gap: 1.5rem;">
      <!-- 문제 1 -->
      <div style="background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; padding: 1.5rem;">
        <h3 style="color: var(--accent-secondary); margin-top: 0; margin-bottom: 0.75rem; font-size: 1.15rem;">문제 1. 지붕 위 리스폰/금고 설치 버그</h3>
        <p style="margin: 0 0 0.5rem 0; color: var(--text-primary);"><strong>원인:</strong> 리스폰과 금고 놓기 과정에서 플레이어가 걸어갈 수 없는 지붕 위 등 비정상적인 위치가 선택되는 문제 발생</p>
        <p style="margin: 0; color: var(--text-secondary);"><strong>해결:</strong> 내비메시(NavMesh) 및 보행 가능 여부를 검사하여 금고와 리스폰 위치에서 실제로 걸어갈 수 있는 곳만 허용하도록 판정 로직 수정</p>
      </div>

      <!-- 문제 2 -->
      <div style="background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; padding: 1.5rem;">
        <h3 style="color: var(--accent-secondary); margin-top: 0; margin-bottom: 0.75rem; font-size: 1.15rem;">문제 2. 금고 입력 중 사망 및 플레이어 퇴장 예외 상황</h3>
        <p style="margin: 0 0 0.5rem 0; color: var(--text-primary);"><strong>원인:</strong> 금고 입력 도중 사망하거나 금고를 든 플레이어가 게임을 나가버리는 등의 예외 상황에서 게임 상태가 꼬일 위험 존재</p>
        <p style="margin: 0; color: var(--text-secondary);"><strong>해결:</strong> 규칙 정립 (입력 중 사망 시 기회 유지 후 팀원이 재입력, 든 사람이 나가면 같은 팀 다른 사람에게 전달) 및 서버 검증 로직 추가</p>
      </div>

      <!-- 문제 3 -->
      <div style="background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; padding: 1.5rem;">
        <h3 style="color: var(--accent-secondary); margin-top: 0; margin-bottom: 0.75rem; font-size: 1.15rem;">문제 3. 잦은 규칙 변경으로 인한 혼선</h3>
        <p style="margin: 0 0 0.5rem 0; color: var(--text-primary);"><strong>원인:</strong> 회의 때마다 게임 규칙이 자주 바뀌어 문서와 코드 간의 정합성이 어긋날 우려</p>
        <p style="margin: 0; color: var(--text-secondary);"><strong>해결:</strong> 규칙이 바뀔 때마다 문서와 코드를 즉각 동기화하여 팀원 간 기준이 어긋나지 않도록 철저히 관리</p>
      </div>
    </div>
  </div>

  <!-- 링크 모음 -->
  <div style="display: flex; gap: 1rem; margin-bottom: 3rem; justify-content: center;">
    <a href="https://github.com/NBcampUnrealTrack/10th-Team6-CH4-Project" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
      <i class="fa-brands fa-github"></i> GitHub Repository
    </a>
    <a href="https://velog.io/@codnjs623/TIL93" target="_blank" rel="noopener noreferrer" class="btn btn-outline" style="color: var(--accent-secondary); border-color: var(--accent-secondary);">
      <i class="fa-solid fa-blog"></i> 회고 글 보기
    </a>
  </div>
</div>
