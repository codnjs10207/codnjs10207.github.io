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
    <p style="font-size: 1.15rem; color: var(--text-secondary); line-height: 1.6;">폐쇄 병동에서 좀비를 피해 퍼즐을 풀고 카드키를 모아 탈출하는 서바이벌 호러 FPS</p>
    
    <div class="project-tags" style="display: flex; gap: 0.5rem; margin-top: 1rem; flex-wrap: wrap;">
      <span>Unreal Engine 5.4</span>
      <span>C++</span>
      <span>Blueprint</span>
      <span>Git/GitHub</span>
      <span>Horror FPS</span>
      <span>Survival</span>
    </div>
  </div>

  <!-- 썸네일 이미지 영역 -->
  <div style="width: 100%; aspect-ratio: 16 / 9; border-radius: 16px; overflow: hidden; margin-bottom: 3rem; border: 1px solid var(--border-color); box-shadow: var(--shadow-md);">
    <img src="{{ '/assets/images/deadhospital.png' | relative_url }}" alt="Dead Hospital: Code Exit" style="width: 100%; height: 100%; object-fit: cover;">
  </div>

  <!-- 게임 플레이 영상 또는 GIF 영역 -->
  <div style="width: 100%; aspect-ratio: 16 / 9; border-radius: 16px; overflow: hidden; margin-bottom: 3rem; border: 1px solid var(--border-color); background: var(--bg-card); display: flex; align-items: center; justify-content: center; flex-direction: column; position: relative;">
    <div style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); z-index: 1; pointer-events: none;"></div>
    <i class="fa-solid fa-play-circle" style="font-size: 3rem; color: #fff; margin-bottom: 1rem;"></i>
    <p style="margin: 0; font-size: 1.1rem; font-weight: 600; color: var(--text-primary);">게임 플레이 영상 (임시)</p>
    <p style="margin: 0.5rem 0 0 0; font-size: 0.9rem; color: var(--text-secondary);">실제 플레이 영상이 여기에 표시됩니다</p>
  </div>

  <!-- 맡은 역할 -->
  <div style="margin-bottom: 3rem;">
    <h2 style="font-size: 1.5rem; color: var(--text-primary); border-bottom: 1px solid var(--border-color); padding-bottom: 0.75rem; margin-bottom: 1.25rem;">
      <i class="fa-solid fa-user-gear text-gradient-icon"></i> 맡은 역할
    </h2>
    <p style="font-size: 1.05rem; color: var(--text-secondary); line-height: 1.7; background: var(--bg-card); padding: 1.25rem; border-radius: 12px; border: 1px solid var(--border-color);">
      C++ 코어 로직 담당. 캐릭터, 전투, 인벤토리를 구현했고 에셋 선정과 관리에도 참여했습니다.
    </p>
  </div>

  <!-- 구현한 것 -->
  <div style="margin-bottom: 3rem;">
    <h2 style="font-size: 1.5rem; color: var(--text-primary); border-bottom: 1px solid var(--border-color); padding-bottom: 0.75rem; margin-bottom: 1.25rem;">
      <i class="fa-solid fa-code text-gradient-icon"></i> 구현한 것
    </h2>
    <ul style="display: flex; flex-direction: column; gap: 1rem; padding-left: 1.25rem; color: var(--text-secondary); line-height: 1.6; font-size: 1.05rem;">
      <li><strong>캐릭터 클래스</strong>: ASpartaCharacter 구현 및 입력 바인딩</li>
      <li><strong>전투 컴포넌트</strong>: UCombatComponent: 무기 데이터(FWeaponData)를 TMap으로 관리, 공격/피격 처리, 재장전, 재장전 취소, 사망 처리</li>
      <li><strong>인벤토리 시스템</strong>: 아이템 관리 및 장착 시스템 구축</li>
      <li><strong>전술 권총</strong>: M12-옵서버 모델 및 기능 구현</li>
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
        <h3 style="color: var(--accent-secondary); margin-top: 0; margin-bottom: 0.75rem; font-size: 1.15rem;">아이템 파트와의 연동</h3>
        <p style="margin: 0 0 0.5rem 0; color: var(--text-primary);"><strong>문제:</strong> 아이템 담당 팀원이 탄약 수량과 재장전 함수의 위치, 인벤토리와의 관계를 물어봤습니다.</p>
        <p style="margin: 0; color: var(--text-secondary);"><strong>해결:</strong> 무기 데이터 구조, 현재 탄약 조회 함수, 재장전 관련 함수, 탄약 변경 델리게이트, 전투 컴포넌트가 인벤토리를 직접 참조하지 않는 구조를 정리해서 전달했습니다.</p>
      </div>

      <!-- 문제 2 -->
      <div style="background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; padding: 1.5rem;">
        <h3 style="color: var(--accent-secondary); margin-top: 0; margin-bottom: 0.75rem; font-size: 1.15rem;">블루프린트 컴파일 에러</h3>
        <p style="margin: 0 0 0.5rem 0; color: var(--text-primary);"><strong>문제:</strong> 플레이할 때 외부 에셋 블루프린트 5개에서 컴파일 에러가 났습니다.</p>
        <p style="margin: 0 0 0.5rem 0; color: var(--text-secondary);"><strong>원인:</strong> 에셋을 가져오면서 클래스 참조가 끊어진 것으로 보였습니다.</p>
        <p style="margin: 0; color: var(--text-secondary);"><strong>해결:</strong> 에러 노드를 찾아 새로고침하고 핀을 다시 연결해 컴파일을 복구했습니다.</p>
      </div>

      <!-- 문제 3 -->
      <div style="background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; padding: 1.5rem;">
        <h3 style="color: var(--accent-secondary); margin-top: 0; margin-bottom: 0.75rem; font-size: 1.15rem;">에셋 임포트 꼬임 방지</h3>
        <p style="margin: 0 0 0.5rem 0; color: var(--text-primary);"><strong>문제:</strong> 에셋을 가져올 때 파일이 빠지거나 메타데이터가 꼬일 수 있었습니다.</p>
        <p style="margin: 0 0 0.5rem 0; color: var(--text-secondary);"><strong>해결:</strong> 각자 맡은 에셋을 zip으로 묶어 공유 드라이브에 올리는 규칙을 정했습니다.</p>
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
