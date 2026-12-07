# personal-blog-web
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>헬코의 소소한 살림 & 일상 기록장</title>
  <style>
    /* ==========================================================================
       1. 디자인 토큰 및 기본 초기화 (외부 CDN 없는 100% 자체 CSS)
       ========================================================================== */
    :root {
      --bg-cream-50: #FAF7F2;
      --bg-cream-100: #F4EFE6;
      --bg-cream-200: #EAE1D2;
      --bg-card: #FFFFFF;
      --text-wood-800: #3A3028;
      --text-wood-700: #52443A;
      --text-wood-600: #6E5E52;
      --text-wood-500: #8D7C6E;
      --accent-sage: #5E7D68;
      --accent-sage-light: #EBF1ED;
      --accent-terracotta: #B86B4B;
      --accent-rose: #D9534F;
      --accent-rose-light: #FDF0F0;
      --border-color: #E5DCCD;
      --shadow-sm: 0 2px 8px rgba(58, 48, 40, 0.05);
      --shadow-md: 0 8px 24px rgba(58, 48, 40, 0.09);
      --shadow-lg: 0 16px 40px rgba(58, 48, 40, 0.16);
      --font-serif: "Batang", "AppleMyungjo", "NanumMyeongjo", Georgia, serif;
      --font-sans: -apple-system, BlinkMacSystemFont, "Malgun Gothic", "Apple SD Gothic Neo", sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg-cream-50);
      color: var(--text-wood-800);
      font-family: var(--font-sans);
      line-height: 1.65;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      -webkit-font-smoothing: antialiased;
    }

    button, input, select, textarea {
      font-family: inherit;
      color: inherit;
    }

    button {
      cursor: pointer;
      border: none;
      background: none;
    }

    /* ==========================================================================
       2. 상단 헤더 영역 (인라인 타이틀/소개글 수정 및 백업/글쓰기 버튼)
       ========================================================================== */
    .site-header {
      background-color: rgba(244, 239, 230, 0.92);
      border-bottom: 1px solid var(--border-color);
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(6px);
    }

    .header-inner {
      max-width: 1024px;
      margin: 0 auto;
      padding: 20px 20px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
    }

    .brand-area {
      flex: 1 1 320px;
    }

    .title-wrap {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      padding: 2px 6px;
      margin-left: -6px;
      border-radius: 8px;
      transition: background-color 0.2s;
    }

    .title-wrap:hover {
      background-color: var(--bg-cream-200);
    }

    .blog-title {
      font-family: var(--font-serif);
      font-size: 1.55rem;
      font-weight: 700;
      color: var(--text-wood-800);
      letter-spacing: -0.02em;
    }

    .edit-hint {
      font-size: 0.8rem;
      color: var(--text-wood-500);
      opacity: 0.7;
    }

    .subtitle-wrap {
      display: flex;
      align-items: center;
      gap: 6px;
      margin-top: 4px;
      cursor: pointer;
      padding: 2px 6px;
      margin-left: -6px;
      border-radius: 6px;
      transition: background-color 0.2s;
    }

    .subtitle-wrap:hover {
      background-color: var(--bg-cream-200);
    }

    .blog-subtitle {
      font-size: 0.9rem;
      color: var(--text-wood-600);
    }

    .inline-edit-input {
      width: 100%;
      max-width: 480px;
      padding: 6px 10px;
      border: 1.5px solid var(--text-wood-700);
      border-radius: 8px;
      background: #FFFFFF;
      font-size: 1.1rem;
      outline: none;
    }

    .inline-edit-input.sub {
      font-size: 0.9rem;
      margin-top: 4px;
    }

    .header-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 9px 15px;
      border-radius: 10px;
      font-size: 0.85rem;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    .btn-secondary {
      background-color: #FFFFFF;
      color: var(--text-wood-700);
      border: 1px solid var(--border-color);
      box-shadow: var(--shadow-sm);
    }

    .btn-secondary:hover {
      background-color: var(--bg-cream-100);
    }

    .btn-primary {
      background-color: var(--text-wood-700);
      color: #FAF7F2;
      box-shadow: var(--shadow-sm);
    }

    .btn-primary:hover {
      background-color: var(--text-wood-800);
      transform: translateY(-1px);
    }

    .btn-danger {
      background-color: var(--accent-rose-light);
      color: var(--accent-rose);
      border: 1px solid rgba(217, 83, 79, 0.25);
    }

    .btn-danger:hover {
      background-color: var(--accent-rose);
      color: #FFFFFF;
    }

    /* ==========================================================================
       3. 메인 컨테이너 & 필터/검색 바
       ========================================================================== */
    .main-container {
      flex: 1;
      width: 100%;
      max-width: 1024px;
      margin: 0 auto;
      padding: 28px 20px 60px;
    }

    .filter-toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 14px;
      margin-bottom: 18px;
    }

    .category-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .cat-pill {
      padding: 7px 14px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 500;
      background-color: #FFFFFF;
      color: var(--text-wood-600);
      border: 1px solid var(--border-color);
      transition: all 0.2s;
    }

    .cat-pill:hover {
      background-color: var(--bg-cream-100);
    }

    .cat-pill.active {
      background-color: var(--text-wood-700);
      color: #FAF7F2;
      border-color: var(--text-wood-700);
    }

    .cat-count {
      font-size: 0.75rem;
      opacity: 0.8;
      margin-left: 3px;
    }

    .search-box {
      position: relative;
      width: 100%;
      max-width: 280px;
    }

    .search-input {
      width: 100%;
      padding: 9px 34px 9px 14px;
      border-radius: 10px;
      border: 1px solid var(--border-color);
      background-color: #FFFFFF;
      font-size: 0.88rem;
      outline: none;
      transition: border-color 0.2s;
    }

    .search-input:focus {
      border-color: var(--text-wood-600);
    }

    .search-clear {
      position: absolute;
      right: 10px;
      top: 50%;
      transform: translateY(-50%);
      font-size: 0.85rem;
      color: var(--text-wood-500);
      padding: 2px 5px;
    }

    .status-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.82rem;
      color: var(--text-wood-500);
      margin-bottom: 18px;
      padding: 0 2px;
    }

    /* ==========================================================================
       4. 카드형 게시글 그리드 레이아웃
       ========================================================================== */
    .posts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
      gap: 20px;
    }

    .post-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 16px;
      padding: 22px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: var(--shadow-sm);
      cursor: pointer;
      transition: transform 0.22s ease, box-shadow 0.22s ease;
    }

    .post-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-md);
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }

    .emoji-badge {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background-color: var(--bg-cream-100);
      border: 1px solid var(--border-color);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.45rem;
    }

    .cat-tag {
      padding: 4px 11px;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 600;
      background-color: var(--accent-sage-light);
      color: var(--accent-sage);
    }

    .card-title {
      font-family: var(--font-serif);
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--text-wood-800);
      margin-bottom: 10px;
      line-height: 1.45;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .card-excerpt {
      font-size: 0.88rem;
      color: var(--text-wood-600);
      line-height: 1.6;
      margin-bottom: 18px;
      display: -webkit-box;
      -webkit-line-clamp: 3;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .card-footer {
      padding-top: 12px;
      border-top: 1px solid var(--bg-cream-100);
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.78rem;
      color: var(--text-wood-500);
    }

    .card-meta-left {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .card-actions {
      display: flex;
      align-items: center;
      gap: 4px;
    }

    .icon-btn {
      padding: 5px 7px;
      border-radius: 8px;
      font-size: 0.85rem;
      color: var(--text-wood-500);
      transition: background-color 0.15s, color 0.15s;
    }

    .icon-btn:hover {
      background-color: var(--bg-cream-100);
      color: var(--text-wood-800);
    }

    .icon-btn.liked {
      color: var(--accent-rose);
    }

    .empty-box {
      text-align: center;
      padding: 64px 20px;
      background-color: #FFFFFF;
      border: 1px dashed var(--border-color);
      border-radius: 16px;
    }

    .empty-box .empty-icon {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }

    /* ==========================================================================
       5. 모달 공통 및 글쓰기/상세보기 모달 스타일
       ========================================================================== */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background-color: rgba(42, 34, 28, 0.52);
      z-index: 50;
      align-items: center;
      justify-content: center;
      padding: 16px;
      overflow-y: auto;
    }

    .modal-overlay.open {
      display: flex;
    }

    .modal-dialog {
      background-color: var(--bg-cream-50);
      width: 100%;
      max-width: 680px;
      max-height: 90vh;
      border-radius: 20px;
      border: 1px solid var(--border-color);
      box-shadow: var(--shadow-lg);
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .modal-dialog.small {
      max-width: 400px;
    }

    .modal-header {
      padding: 16px 22px;
      background-color: var(--bg-cream-100);
      border-bottom: 1px solid var(--border-color);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .modal-header h2 {
      font-family: var(--font-serif);
      font-size: 1.15rem;
      font-weight: 700;
    }

    .modal-body {
      padding: 22px;
      overflow-y: auto;
      flex: 1;
    }

    .modal-footer {
      padding: 14px 22px;
      background-color: var(--bg-cream-100);
      border-top: 1px solid var(--border-color);
      display: flex;
      justify-content: flex-end;
      gap: 8px;
    }

    /* 폼 요소 */
    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      margin-bottom: 16px;
    }

    @media (max-width: 560px) {
      .form-row { grid-template-columns: 1fr; }
    }

    .form-group {
      margin-bottom: 16px;
    }

    .form-label {
      display: block;
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--text-wood-700);
      margin-bottom: 6px;
    }

    .form-control {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border-color);
      border-radius: 10px;
      background-color: #FFFFFF;
      font-size: 0.92rem;
      outline: none;
    }

    .form-control:focus {
      border-color: var(--text-wood-600);
    }

    textarea.form-control {
      min-height: 190px;
      resize: vertical;
      line-height: 1.65;
    }

    .emoji-picker {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      background: #FFFFFF;
      padding: 6px;
      border: 1px solid var(--border-color);
      border-radius: 10px;
    }

    .emoji-option {
      width: 32px;
      height: 32px;
      border-radius: 8px;
      font-size: 1.15rem;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .emoji-option.selected {
      background-color: var(--bg-cream-200);
      outline: 1.5px solid var(--text-wood-700);
    }

    .format-toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
    }

    .format-btns {
      display: flex;
      gap: 6px;
    }

    .fmt-btn {
      padding: 3px 9px;
      font-size: 0.78rem;
      background: #FFFFFF;
      border: 1px solid var(--border-color);
      border-radius: 6px;
      color: var(--text-wood-700);
    }

    .fmt-btn:hover {
      background: var(--bg-cream-200);
    }

    /* 상세 보기 본문 서식 */
    .detail-hero {
      text-align: center;
      padding-bottom: 20px;
      border-bottom: 1px solid var(--border-color);
      margin-bottom: 24px;
    }

    .detail-hero .big-emoji {
      font-size: 2.8rem;
      margin-bottom: 10px;
    }

    .detail-hero h1 {
      font-family: var(--font-serif);
      font-size: 1.6rem;
      line-height: 1.4;
      color: var(--text-wood-800);
    }

    .detail-article {
      font-size: 0.98rem;
      line-height: 1.85;
      color: var(--text-wood-800);
      word-break: break-word;
    }

    .detail-article p {
      margin-bottom: 12px;
    }

    .detail-article strong {
      background-color: var(--bg-cream-200);
      padding: 1px 4px;
      border-radius: 4px;
    }

    .detail-article blockquote {
      border-left: 4px solid var(--text-wood-600);
      background-color: var(--bg-cream-100);
      padding: 12px 16px;
      margin: 14px 0;
      border-radius: 0 10px 10px 0;
      font-family: var(--font-serif);
      font-style: italic;
      color: var(--text-wood-700);
    }

    .detail-article .bullet-line {
      padding-left: 16px;
      position: relative;
      margin-bottom: 8px;
    }

    .detail-article .bullet-line::before {
      content: "•";
      position: absolute;
      left: 2px;
      color: var(--text-wood-600);
      font-weight: bold;
    }

    .detail-tags-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-top: 28px;
      padding-top: 18px;
      border-top: 1px solid var(--border-color);
    }

    .tag-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .tag-chip {
      padding: 4px 10px;
      border-radius: 999px;
      background-color: var(--bg-cream-200);
      font-size: 0.8rem;
      color: var(--text-wood-700);
      cursor: pointer;
    }

    .tag-chip:hover {
      background-color: var(--border-color);
    }

    .like-pill-btn {
      padding: 7px 16px;
      border-radius: 999px;
      border: 1px solid var(--border-color);
      background: #FFFFFF;
      font-size: 0.85rem;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .like-pill-btn.liked {
      background: var(--accent-rose-light);
      border-color: var(--accent-rose);
      color: var(--accent-rose);
    }

    /* 댓글 영역 */
    .comments-box {
      margin-top: 26px;
      background-color: var(--bg-cream-100);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 18px;
    }

    .comments-title {
      font-size: 0.92rem;
      font-weight: 700;
      margin-bottom: 12px;
    }

    .comment-form {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 16px;
    }

    .comment-author-input {
      width: 110px;
      padding: 8px 10px;
      border: 1px solid var(--border-color);
      border-radius: 8px;
      background: #FFFFFF;
      font-size: 0.85rem;
    }

    .comment-text-input {
      flex: 1;
      min-width: 180px;
      padding: 8px 12px;
      border: 1px solid var(--border-color);
      border-radius: 8px;
      background: #FFFFFF;
      font-size: 0.85rem;
    }

    .comment-item {
      background: #FFFFFF;
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 12px 14px;
      margin-bottom: 8px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
    }

    .comment-meta {
      font-size: 0.78rem;
      color: var(--text-wood-500);
      margin-bottom: 4px;
    }

    .comment-meta strong {
      color: var(--text-wood-800);
      margin-right: 6px;
    }

    /* 토스트 알림 & 푸터 */
    .toast-container {
      position: fixed;
      bottom: 20px;
      right: 20px;
      z-index: 100;
      display: flex;
      flex-direction: column;
      gap: 8px;
      pointer-events: none;
    }

    .toast {
      background-color: var(--text-wood-800);
      color: #FAF7F2;
      padding: 11px 18px;
      border-radius: 12px;
      font-size: 0.86rem;
      box-shadow: var(--shadow-md);
      animation: fadeInUp 0.25s ease;
    }

    .toast.error {
      background-color: var(--accent-rose);
    }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .site-footer {
      border-top: 1px solid var(--border-color);
      background-color: var(--bg-cream-100);
      padding: 18px 20px;
      font-size: 0.8rem;
      color: var(--text-wood-500);
    }

    .footer-inner {
      max-width: 1024px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .hidden {
      display: none !important;
    }
  </style>
</head>
<body>

  <!-- 토스트 메시지 영역 -->
  <div id="toast-container" class="toast-container"></div>

  <!-- 상단 헤더 -->
  <header class="site-header">
    <div class="header-inner">
      <div class="brand-area">
        <div id="title-display-wrap" class="title-wrap" onclick="startEditMeta('title')" title="클릭하여 블로그 이름 수정">
          <span>🌿</span>
          <h1 id="blog-title-text" class="blog-title">헬코의 소소한 살림 & 일상 기록장</h1>
          <span class="edit-hint">✎</span>
        </div>
        <input type="text" id="blog-title-input" class="inline-edit-input hidden" onblur="finishEditMeta('title')" onkeydown="handleMetaKey(event, 'title')" />

        <div id="subtitle-display-wrap" class="subtitle-wrap" onclick="startEditMeta('subtitle')" title="클릭하여 소개글 수정">
          <p id="blog-subtitle-text" class="blog-subtitle">가성비 살림 꿀팁과 따뜻한 일상을 차곡차곡 기록합니다.</p>
          <span class="edit-hint">✎</span>
        </div>
        <input type="text" id="blog-subtitle-input" class="inline-edit-input sub hidden" onblur="finishEditMeta('subtitle')" onkeydown="handleMetaKey(event, 'subtitle')" />
      </div>

      <div class="header-actions">
        <button type="button" class="btn btn-secondary" onclick="exportBackup()">⬇ 백업</button>
        <label class="btn btn-secondary" style="cursor:pointer;">
          ⬆ 복원
          <input type="file" id="import-input" accept=".json" class="hidden" onchange="importBackup(event)" />
        </label>
        <button type="button" class="btn btn-primary" onclick="openEditor()">✒ 새 글 쓰기</button>
      </div>
    </div>
  </header>

  <!-- 메인 콘텐츠 -->
  <main class="main-container">
    <div class="filter-toolbar">
      <div id="category-bar" class="category-tabs"></div>
      <div class="search-box">
        <input type="text" id="search-input" class="search-input" placeholder="제목, 내용, 태그 검색..." oninput="onSearchInput(this.value)" />
        <button type="button" id="search-clear-btn" class="search-clear hidden" onclick="clearSearch()">✕</button>
      </div>
    </div>

    <div class="status-bar">
      <span id="post-count-label">총 0개의 기록</span>
      <span id="active-filter-label"></span>
    </div>

    <div id="posts-grid" class="posts-grid"></div>

    <div id="empty-state" class="empty-box hidden">
      <div class="empty-icon">🍂</div>
      <h3 style="font-family:var(--font-serif); margin-bottom:6px;">표시할 기록이 없습니다</h3>
      <p style="font-size:0.88rem; color:var(--text-wood-500); margin-bottom:16px;">새로운 일상을 기록하거나 검색 조건을 변경해 보세요.</p>
      <button type="button" class="btn btn-primary" onclick="openEditor()">+ 첫 번째 글 작성하기</button>
    </div>
  </main>

  <!-- 푸터 -->
  <footer class="site-footer">
    <div class="footer-inner">
      <span>모든 기록은 현재 브라우저에 자동 저장되며 JSON 파일로 백업할 수 있습니다.</span>
      <button type="button" style="text-decoration:underline;" onclick="confirmResetSample()">샘플 데이터 초기화</button>
    </div>
  </footer>

  <!-- ==========================================================================
       모달 1: 글쓰기 / 수정 모달
       ========================================================================== -->
  <div id="editor-modal" class="modal-overlay" onclick="if(event.target===this) closeEditor()">
    <div class="modal-dialog">
      <div class="modal-header">
        <h2 id="editor-heading">새로운 기록 남기기</h2>
        <button type="button" class="icon-btn" onclick="closeEditor()">✕</button>
      </div>
      <form id="post-form" class="modal-body" onsubmit="handleSavePost(event)">
        <input type="hidden" id="edit-id" />
        <div class="form-row">
          <div>
            <label class="form-label" for="input-category">카테고리</label>
            <select id="input-category" class="form-control">
              <option value="살림꿀팁">살림꿀팁</option>
              <option value="일상기록">일상기록</option>
              <option value="책·문화">책·문화</option>
              <option value="기타">기타</option>
            </select>
          </div>
          <div>
            <label class="form-label">이모지 배지</label>
            <div id="emoji-picker" class="emoji-picker"></div>
            <input type="hidden" id="input-emoji" value="🧺" />
          </div>
        </div>

        <div class="form-group">
          <label class="form-label" for="input-title">제목</label>
          <input type="text" id="input-title" class="form-control" required placeholder="기록의 제목을 입력하세요" />
        </div>

        <div class="form-group">
          <div class="format-toolbar">
            <label class="form-label" for="input-content" style="margin-bottom:0;">본문 내용</label>
            <div class="format-btns">
              <button type="button" class="fmt-btn" onclick="applyFormat('**', '**')"><strong>B</strong> 강조</button>
              <button type="button" class="fmt-btn" onclick="applyFormat('\n> ', '')">❝ 인용구</button>
              <button type="button" class="fmt-btn" onclick="applyFormat('\n• ', '')">• 목록</button>
            </div>
          </div>
          <textarea id="input-content" class="form-control" required placeholder="오늘의 살림 팁이나 소소한 일상을 자유롭게 적어보세요..."></textarea>
        </div>

        <div class="form-group" style="margin-bottom:0;">
          <label class="form-label" for="input-tags">태그 (쉼표로 구분)</label>
          <input type="text" id="input-tags" class="form-control" placeholder="예: 미니멀살림, 주방정리, 홈카페" />
        </div>
      </form>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" onclick="closeEditor()">취소</button>
        <button type="submit" form="post-form" class="btn btn-primary">저장하기</button>
      </div>
    </div>
  </div>

  <!-- ==========================================================================
       모달 2: 게시글 상세 보기 & 댓글 모달
       ========================================================================== -->
  <div id="detail-modal" class="modal-overlay" onclick="if(event.target===this) closeDetail()">
    <div class="modal-dialog">
      <div class="modal-header">
        <div style="display:flex; align-items:center; gap:8px;">
          <span id="detail-cat" class="cat-tag">카테고리</span>
          <span id="detail-date" style="font-size:0.8rem; color:var(--text-wood-500);">2026.12.07</span>
        </div>
        <div style="display:flex; align-items:center; gap:4px;">
          <button type="button" class="icon-btn" onclick="copyPostLink()" title="고유 링크 복사">🔗 링크복사</button>
          <button type="button" id="detail-edit-btn" class="icon-btn" title="수정">✎ 수정</button>
          <button type="button" id="detail-del-btn" class="icon-btn" style="color:var(--accent-rose);" title="삭제">🗑 삭제</button>
          <button type="button" class="icon-btn" onclick="closeDetail()">✕</button>
        </div>
      </div>

      <div id="detail-scroll" class="modal-body">
        <div class="detail-hero">
          <div id="detail-emoji" class="big-emoji">🧺</div>
          <h1 id="detail-title">제목</h1>
        </div>

        <article id="detail-body" class="detail-article"></article>

        <div class="detail-tags-bar">
          <div id="detail-tags" class="tag-chips"></div>
          <button type="button" id="detail-like-btn" class="like-pill-btn">♥ 공감하기</button>
        </div>

        <!-- 댓글 섹션 -->
        <div class="comments-box">
          <div class="comments-title">💬 작은 메모 & 댓글 (<span id="detail-comment-count">0</span>)</div>
          <form class="comment-form" onsubmit="handleAddComment(event)">
            <input type="text" id="comment-author" class="comment-author-input" placeholder="이름 (나)" maxlength="15" />
            <input type="text" id="comment-text" class="comment-text-input" required placeholder="이 기록에 남길 메모를 입력하세요..." />
            <button type="submit" class="btn btn-primary" style="padding:8px 14px;">등록</button>
          </form>
          <div id="comments-list"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- ==========================================================================
       모달 3: 커스텀 확인 대화상자 (confirm 대체)
       ========================================================================== -->
  <div id="confirm-modal" class="modal-overlay">
    <div class="modal-dialog small">
      <div class="modal-header">
        <h2 id="confirm-title">확인</h2>
      </div>
      <div class="modal-body">
        <p id="confirm-msg" style="font-size:0.92rem; color:var(--text-wood-700);"></p>
      </div>
      <div class="modal-footer">
        <button type="button" id="confirm-cancel" class="btn btn-secondary">취소</button>
        <button type="button" id="confirm-ok" class="btn btn-danger">확인</button>
      </div>
    </div>
  </div>

  <script>
    /* ==========================================================================
       1. 상태 및 초기 데이터 정의
       ========================================================================== */
    const STORAGE_KEY = 'helko_personal_blog_v2';
    const CATEGORIES = ['전체', '살림꿀팁', '일상기록', '책·문화', '기타'];
    const EMOJIS = ['🧺', '☕', '🌿', '📚', '🕯️', '🍞', '🧹', '🪴', '✉️', '🎧', '✨', '🏡'];

    const SAMPLE_DATA = {
      meta: {
        title: '헬코의 소소한 살림 & 일상 기록장',
        subtitle: '가성비 살림 꿀팁과 따뜻한 일상을 차곡차곡 기록합니다.'
      },
      posts: [
        {
          id: 'post-101',
          category: '살림꿀팁',
          emoji: '🧺',
          title: '주방을 반짝이게 유지하는 매일 5분 미니멀 살림 루틴',
          content: '살림은 한 번에 몰아서 치우는 것보다 매일 5분씩 정돈하는 습관이 훨씬 가볍고 오래갑니다.\n\n**1. 설거지 직후 싱크대 물기 닦기**\n마른 행주로 수전과 싱크대 상판의 물기만 닦아주어도 물때가 생기지 않아 항상 새것처럼 유지됩니다.\n\n**2. 조리대 위 물건 비우기**\n자주 쓰는 양념통도 서랍 안으로 넣어두면 주방이 넓어 보이고 기름때 청소가 간편해집니다.\n\n> "깨끗하게 정돈된 부엌은 내일의 나를 위한 가장 다정한 배려입니다."\n\n• 자기 전 행주 열탕 소독하기\n• 음식물 쓰레기는 그날 바로 비우기',
          tags: ['살림꿀팁', '주방정리', '미니멀라이프'],
          createdAt: '2026-12-07T09:30:00.000Z',
          liked: true,
          comments: [
            { id: 'c-1', author: '헬코', text: '싱크대 물기 닦기는 습관이 되니 정말 개운해요!', createdAt: '2026-12-07T10:15:00.000Z' }
          ]
        },
        {
          id: 'post-102',
          category: '일상기록',
          emoji: '☕',
          title: '햇살 좋은 오후, 직접 내린 드립 커피와 베란다 화분 돌보기',
          content: '창가로 들어오는 겨울 햇살이 유난히 포근한 오후입니다. 원두를 천천히 갈아 따뜻한 드립 커피 한 잔을 내렸습니다.\n\n베란다에 둔 고무나무와 몬스테라 잎을 젖은 천으로 닦아주니 초록빛이 한결 선명해졌습니다. 작은 식물이 새순을 틔우는 모습을 볼 때마다 일상의 작은 에너지를 얻곤 합니다.',
          tags: ['일상기록', '홈카페', '식물집사'],
          createdAt: '2026-12-06T14:20:00.000Z',
          liked: false,
          comments: []
        },
        {
          id: 'post-103',
          category: '책·문화',
          emoji: '📚',
          title: '잠들기 전 20분, 마음의 온도를 높이는 독서 메모',
          content: '하루를 마무리하며 스마트폰 대신 종이책을 펼치는 시간을 갖고 있습니다.\n\n> 거창한 변화가 아니어도 좋다. 오늘 내가 읽은 한 문장이 내일의 시선을 조금 더 따뜻하게 만들어 준다면 그것으로 충분하다.\n\n좋은 문장을 발견할 때마다 이렇게 기록장에 남겨두면, 나중에 다시 꺼내 읽을 때 큰 위로가 됩니다.',
          tags: ['독서노트', '기록습관', '밤독서'],
          createdAt: '2026-12-05T21:10:00.000Z',
          liked: true,
          comments: []
        }
      ]
    };

    let appState = {
      meta: { ...SAMPLE_DATA.meta },
      posts: [],
      selectedCategory: '전체',
      searchQuery: '',
      viewingPostId: null
    };

    /* ==========================================================================
       2. 스토리지 안전 입출력 (iframe/샌드박스 예외 처리 포함)
       ========================================================================== */
    function loadFromStorage() {
      try {
        const raw = window.localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.posts)) {
            appState.meta = parsed.meta || { ...SAMPLE_DATA.meta };
            appState.posts = parsed.posts;
            return;
          }
        }
      } catch (err) {
        console.warn('localStorage 읽기 제한 환경:', err);
      }
      appState.meta = { ...SAMPLE_DATA.meta };
      appState.posts = JSON.parse(JSON.stringify(SAMPLE_DATA.posts));
      saveToStorage();
    }

    function saveToStorage() {
      try {
        window.localStorage.setItem(STORAGE_KEY, JSON.stringify({
          meta: appState.meta,
          posts: appState.posts
        }));
      } catch (err) {
        console.warn('localStorage 쓰기 제한 환경:', err);
      }
    }

    /* ==========================================================================
       3. 초기화 및 해시 링크 처리
       ========================================================================== */
    window.addEventListener('DOMContentLoaded', () => {
      loadFromStorage();
      renderEmojiPicker();
      renderHeaderMeta();
      renderCategories();
      renderPosts();
      checkHashRoute();
    });

    function checkHashRoute() {
      try {
        const hash = window.location.hash;
        if (hash && hash.startsWith('#post-')) {
          const targetId = hash.slice(1);
          const exists = appState.posts.find(p => p.id === targetId);
          if (exists) openDetail(targetId);
        }
      } catch (e) {}
    }

    /* ==========================================================================
       4. 블로그 타이틀 및 소개글 인라인 수정
       ========================================================================== */
    function renderHeaderMeta() {
      document.getElementById('blog-title-text').textContent = appState.meta.title;
      document.getElementById('blog-subtitle-text').textContent = appState.meta.subtitle;
      document.title = appState.meta.title;
    }

    function startEditMeta(field) {
      const wrap = document.getElementById(field === 'title' ? 'title-display-wrap' : 'subtitle-display-wrap');
      const input = document.getElementById(field === 'title' ? 'blog-title-input' : 'blog-subtitle-input');
      wrap.classList.add('hidden');
      input.classList.remove('hidden');
      input.value = appState.meta[field];
      input.focus();
      input.select();
    }

    function finishEditMeta(field) {
      const wrap = document.getElementById(field === 'title' ? 'title-display-wrap' : 'subtitle-display-wrap');
      const input = document.getElementById(field === 'title' ? 'blog-title-input' : 'blog-subtitle-input');
      const val = input.value.trim();
      if (val) {
        appState.meta[field] = val;
        saveToStorage();
        renderHeaderMeta();
        showToast(field === 'title' ? '블로그 이름이 수정되었습니다.' : '소개글이 수정되었습니다.');
      }
      input.classList.add('hidden');
      wrap.classList.remove('hidden');
    }

    function handleMetaKey(e, field) {
      if (e.key === 'Enter') {
        e.preventDefault();
        finishEditMeta(field);
      } else if (e.key === 'Escape') {
        const wrap = document.getElementById(field === 'title' ? 'title-display-wrap' : 'subtitle-display-wrap');
        const input = document.getElementById(field === 'title' ? 'blog-title-input' : 'blog-subtitle-input');
        input.classList.add('hidden');
        wrap.classList.remove('hidden');
      }
    }

    /* ==========================================================================
       5. 카테고리 탭 및 실시간 검색
       ========================================================================== */
    function renderCategories() {
      const bar = document.getElementById('category-bar');
      bar.innerHTML = CATEGORIES.map(cat => {
        const count = cat === '전체'
          ? appState.posts.length
          : appState.posts.filter(p => p.category === cat).length;
        const activeClass = appState.selectedCategory === cat ? 'active' : '';
        return `<button type="button" class="cat-pill ${activeClass}" onclick="selectCategory('${cat}')">${cat}<span class="cat-count">(${count})</span></button>`;
      }).join('');
    }

    function selectCategory(cat) {
      appState.selectedCategory = cat;
      renderCategories();
      renderPosts();
    }

    function onSearchInput(val) {
      appState.searchQuery = val.trim().toLowerCase();
      const clearBtn = document.getElementById('search-clear-btn');
      if (appState.searchQuery) clearBtn.classList.remove('hidden');
      else clearBtn.classList.add('hidden');
      renderPosts();
    }

    function clearSearch() {
      const input = document.getElementById('search-input');
      input.value = '';
      onSearchInput('');
      input.focus();
    }

    /* ==========================================================================
       6. 게시글 목록 렌더링 및 좋아요 토글
       ========================================================================== */
    function renderPosts() {
      const grid = document.getElementById('posts-grid');
      const emptyBox = document.getElementById('empty-state');
      const countLabel = document.getElementById('post-count-label');
      const filterLabel = document.getElementById('active-filter-label');

      const sorted = [...appState.posts].sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
      const filtered = sorted.filter(post => {
        const matchCat = appState.selectedCategory === '전체' || post.category === appState.selectedCategory;
        if (!matchCat) return false;
        if (!appState.searchQuery) return true;
        const q = appState.searchQuery;
        return post.title.toLowerCase().includes(q) ||
               post.content.toLowerCase().includes(q) ||
               (post.tags && post.tags.some(t => t.toLowerCase().includes(q)));
      });

      countLabel.textContent = `총 ${filtered.length}개의 기록`;
      const hints = [];
      if (appState.selectedCategory !== '전체') hints.push(`카테고리: ${appState.selectedCategory}`);
      if (appState.searchQuery) hints.push(`검색어: "${appState.searchQuery}"`);
      filterLabel.textContent = hints.join(' · ');

      if (filtered.length === 0) {
        grid.classList.add('hidden');
        emptyBox.classList.remove('hidden');
        return;
      }

      emptyBox.classList.add('hidden');
      grid.classList.remove('hidden');

      grid.innerHTML = filtered.map(post => {
        const excerpt = post.content.replace(/\*\*(.*?)\*\*/g, '$1').replace(/^[>•]\s?/gm, '').replace(/\n+/g, ' ');
        const commentCount = post.comments ? post.comments.length : 0;
        return `
          <article class="post-card" onclick="openDetail('${post.id}')">
            <div>
              <div class="card-top">
                <div class="emoji-badge">${post.emoji || '📝'}</div>
                <span class="cat-tag">${escapeHTML(post.category)}</span>
              </div>
              <h3 class="card-title">${escapeHTML(post.title)}</h3>
              <p class="card-excerpt">${escapeHTML(excerpt)}</p>
            </div>
            <div class="card-footer">
              <div class="card-meta-left">
                <span>${formatDate(post.createdAt)}</span>
                ${commentCount > 0 ? `<span>💬 ${commentCount}</span>` : ''}
              </div>
              <div class="card-actions" onclick="event.stopPropagation()">
                <button type="button" class="icon-btn ${post.liked ? 'liked' : ''}" onclick="toggleLike('${post.id}')" title="공감">
                  ${post.liked ? '♥' : '♡'}
                </button>
                <button type="button" class="icon-btn" onclick="openEditor('${post.id}')" title="수정">✎</button>
                <button type="button" class="icon-btn" onclick="askDeletePost('${post.id}')" title="삭제">🗑</button>
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    function toggleLike(postId) {
      const post = appState.posts.find(p => p.id === postId);
      if (!post) return;
      post.liked = !post.liked;
      saveToStorage();
      renderPosts();
      if (appState.viewingPostId === postId) {
        updateDetailLikeBtn(post);
      }
    }

    /* ==========================================================================
       7. 글쓰기 / 수정 모달 로직
       ========================================================================== */
    function renderEmojiPicker() {
      const container = document.getElementById('emoji-picker');
      container.innerHTML = EMOJIS.map(em =>
        `<button type="button" class="emoji-option" data-emoji="${em}" onclick="pickEmoji('${em}')">${em}</button>`
      ).join('');
      pickEmoji('🧺');
    }

    function pickEmoji(em) {
      document.getElementById('input-emoji').value = em;
      document.querySelectorAll('.emoji-option').forEach(btn => {
        btn.classList.toggle('selected', btn.dataset.emoji === em);
      });
    }

    function applyFormat(prefix, suffix) {
      const ta = document.getElementById('input-content');
      const start = ta.selectionStart;
      const end = ta.selectionEnd;
      const selected = ta.value.substring(start, end) || '내용';
      ta.value = ta.value.substring(0, start) + prefix + selected + suffix + ta.value.substring(end);
      ta.focus();
      ta.selectionStart = start + prefix.length;
      ta.selectionEnd = start + prefix.length + selected.length;
    }

    function openEditor(postId = null) {
      closeDetail();
      const modal = document.getElementById('editor-modal');
      const heading = document.getElementById('editor-heading');
      const form = document.getElementById('post-form');

      if (postId) {
        const post = appState.posts.find(p => p.id === postId);
        if (!post) return;
        heading.textContent = '기록 수정하기';
        document.getElementById('edit-id').value = post.id;
        document.getElementById('input-category').value = post.category;
        document.getElementById('input-title').value = post.title;
        document.getElementById('input-content').value = post.content;
        document.getElementById('input-tags').value = (post.tags || []).join(', ');
        pickEmoji(post.emoji || '🧺');
      } else {
        heading.textContent = '새로운 기록 남기기';
        form.reset();
        document.getElementById('edit-id').value = '';
        document.getElementById('input-category').value =
          appState.selectedCategory !== '전체' ? appState.selectedCategory : '살림꿀팁';
        pickEmoji('🧺');
      }

      modal.classList.add('open');
      document.getElementById('input-title').focus();
    }

    function closeEditor() {
      document.getElementById('editor-modal').classList.remove('open');
    }

    function handleSavePost(e) {
      e.preventDefault();
      const id = document.getElementById('edit-id').value;
      const category = document.getElementById('input-category').value;
      const emoji = document.getElementById('input-emoji').value;
      const title = document.getElementById('input-title').value.trim();
      const content = document.getElementById('input-content').value.trim();
      const tags = document.getElementById('input-tags').value
        .split(',')
        .map(t => t.trim().replace(/^#/, ''))
        .filter(Boolean);

      if (!title || !content) {
        showToast('제목과 본문 내용을 모두 입력해 주세요.', true);
        return;
      }

      if (id) {
        const idx = appState.posts.findIndex(p => p.id === id);
        if (idx !== -1) {
          appState.posts[idx] = { ...appState.posts[idx], category, emoji, title, content, tags };
          showToast('기록이 수정되었습니다.');
        }
      } else {
        appState.posts.unshift({
          id: 'post-' + Date.now(),
          category,
          emoji,
          title,
          content,
          tags,
          createdAt: new Date().toISOString(),
          liked: false,
          comments: []
        });
        showToast('새 기록이 저장되었습니다.');
      }

      saveToStorage();
      renderCategories();
      renderPosts();
      closeEditor();
    }

    /* ==========================================================================
       8. 상세 보기 모달, 댓글, 해시 링크 복사
       ========================================================================== */
    function openDetail(postId) {
      const post = appState.posts.find(p => p.id === postId);
      if (!post) return;

      appState.viewingPostId = postId;
      document.getElementById('detail-cat').textContent = post.category;
      document.getElementById('detail-date').textContent = formatDate(post.createdAt, true);
      document.getElementById('detail-emoji').textContent = post.emoji || '📝';
      document.getElementById('detail-title').textContent = post.title;
      document.getElementById('detail-body').innerHTML = renderFormattedText(post.content);

      const tagsWrap = document.getElementById('detail-tags');
      if (post.tags && post.tags.length > 0) {
        tagsWrap.innerHTML = post.tags.map(t =>
          `<span class="tag-chip" onclick="filterByTag('${escapeHTML(t)}')">#${escapeHTML(t)}</span>`
        ).join('');
      } else {
        tagsWrap.innerHTML = '<span style="font-size:0.8rem; color:var(--text-wood-500);">등록된 태그가 없습니다.</span>';
      }

      updateDetailLikeBtn(post);
      document.getElementById('detail-like-btn').onclick = () => toggleLike(post.id);
      document.getElementById('detail-edit-btn').onclick = () => openEditor(post.id);
      document.getElementById('detail-del-btn').onclick = () => askDeletePost(post.id);

      renderCommentsList(post);

      const modal = document.getElementById('detail-modal');
      modal.classList.add('open');
      document.getElementById('detail-scroll').scrollTop = 0;
    }

    function closeDetail() {
      document.getElementById('detail-modal').classList.remove('open');
      appState.viewingPostId = null;
    }

    function updateDetailLikeBtn(post) {
      const btn = document.getElementById('detail-like-btn');
      btn.classList.toggle('liked', !!post.liked);
      btn.textContent = post.liked ? '♥ 공감 완료' : '♡ 공감하기';
    }

    function filterByTag(tag) {
      closeDetail();
      appState.selectedCategory = '전체';
      renderCategories();
      const input = document.getElementById('search-input');
      input.value = tag;
      onSearchInput(tag);
    }

    function copyPostLink() {
      if (!appState.viewingPostId) return;
      const baseUrl = window.location.href.split('#')[0];
      const shareUrl = `${baseUrl}#${appState.viewingPostId}`;
      try {
        window.history.replaceState(null, '', `#${appState.viewingPostId}`);
      } catch (e) {}

      // iframe 환경 호환 클립보드 복사 (execCommand 우선 폴백)
      const tempInput = document.createElement('input');
      tempInput.value = shareUrl;
      document.body.appendChild(tempInput);
      tempInput.select();
      let copied = false;
      try {
        copied = document.execCommand('copy');
      } catch (e) {}
      document.body.removeChild(tempInput);

      if (!copied && navigator.clipboard) {
        navigator.clipboard.writeText(shareUrl).catch(() => {});
      }
      showToast('게시글 고유 링크가 복사되었습니다.');
    }

    function renderCommentsList(post) {
      const list = document.getElementById('comments-list');
      const countEl = document.getElementById('detail-comment-count');
      const comments = post.comments || [];
      countEl.textContent = comments.length;

      if (comments.length === 0) {
        list.innerHTML = '<p style="font-size:0.82rem; color:var(--text-wood-500); text-align:center; padding:10px 0;">아직 작성된 메모가 없습니다.</p>';
        return;
      }

      list.innerHTML = comments.map(c => `
        <div class="comment-item">
          <div>
            <div class="comment-meta"><strong>${escapeHTML(c.author)}</strong>${formatDate(c.createdAt, true)}</div>
            <div style="font-size:0.88rem;">${escapeHTML(c.text)}</div>
          </div>
          <button type="button" class="icon-btn" onclick="deleteComment('${post.id}', '${c.id}')" title="삭제">✕</button>
        </div>
      `).join('');
    }

    function handleAddComment(e) {
      e.preventDefault();
      if (!appState.viewingPostId) return;
      const post = appState.posts.find(p => p.id === appState.viewingPostId);
      if (!post) return;

      const authorInput = document.getElementById('comment-author');
      const textInput = document.getElementById('comment-text');
      const text = textInput.value.trim();
      if (!text) return;

      if (!post.comments) post.comments = [];
      post.comments.push({
        id: 'c-' + Date.now(),
        author: authorInput.value.trim() || '나',
        text,
        createdAt: new Date().toISOString()
      });

      saveToStorage();
      textInput.value = '';
      renderCommentsList(post);
      renderPosts();
      showToast('메모가 등록되었습니다.');
    }

    function deleteComment(postId, commentId) {
      const post = appState.posts.find(p => p.id === postId);
      if (!post || !post.comments) return;
      post.comments = post.comments.filter(c => c.id !== commentId);
      saveToStorage();
      renderCommentsList(post);
      renderPosts();
      showToast('메모가 삭제되었습니다.');
    }

    /* ==========================================================================
       9. 삭제, 초기화 및 JSON 백업/복원
       ========================================================================== */
    function askDeletePost(postId) {
      const post = appState.posts.find(p => p.id === postId);
      if (!post) return;
      openConfirm('기록 삭제', `"${post.title}" 글을 삭제하시겠습니까?`, () => {
        appState.posts = appState.posts.filter(p => p.id !== postId);
        saveToStorage();
        if (appState.viewingPostId === postId) closeDetail();
        renderCategories();
        renderPosts();
        showToast('기록이 삭제되었습니다.');
      });
    }

    function confirmResetSample() {
      openConfirm('샘플 데이터 초기화', '현재 데이터를 지우고 초기 샘플 글 3개로 되돌리시겠습니까?', () => {
        appState.meta = { ...SAMPLE_DATA.meta };
        appState.posts = JSON.parse(JSON.stringify(SAMPLE_DATA.posts));
        saveToStorage();
        renderHeaderMeta();
        renderCategories();
        renderPosts();
        showToast('초기 샘플 데이터로 복원되었습니다.');
      });
    }

    function exportBackup() {
      try {
        const payload = JSON.stringify({
          exportedAt: new Date().toISOString(),
          meta: appState.meta,
          posts: appState.posts
        }, null, 2);
        const blob = new Blob([payload], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `helko-blog-backup-${new Date().toISOString().slice(0, 10)}.json`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showToast('JSON 백업 파일이 다운로드되었습니다.');
      } catch (e) {
        showToast('백업 파일 생성 중 오류가 발생했습니다.', true);
      }
    }

    function importBackup(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const data = JSON.parse(ev.target.result);
          if (!data || !Array.isArray(data.posts)) throw new Error('올바른 백업 파일이 아닙니다.');
          openConfirm('데이터 복원', `${data.posts.length}개의 게시글을 불러와 현재 목록을 덮어씁니다.`, () => {
            appState.posts = data.posts;
            if (data.meta && data.meta.title) {
              appState.meta = data.meta;
              saveToStorage();
              renderHeaderMeta();
            } else {
              saveToStorage();
            }
            appState.selectedCategory = '전체';
            renderCategories();
            renderPosts();
            showToast('백업 데이터가 복원되었습니다.');
          });
        } catch (err) {
          showToast(err.message || '파일을 읽을 수 없습니다.', true);
        } finally {
          e.target.value = '';
        }
      };
      reader.readAsText(file);
    }

    /* ==========================================================================
       10. 유틸리티 함수 (XSS 방지, 서식 변환, 토스트, 확인창)
       ========================================================================== */
    function escapeHTML(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function renderFormattedText(raw) {
      const escaped = escapeHTML(raw);
      return escaped.split('\n').map(line => {
        let html = line.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
        if (html.startsWith('&gt; ')) {
          return `<blockquote>${html.slice(5)}</blockquote>`;
        }
        if (html.startsWith('• ')) {
          return `<div class="bullet-line">${html.slice(2)}</div>`;
        }
        if (html.trim() === '') {
          return '<div style="height:8px;"></div>';
        }
        return `<p>${html}</p>`;
      }).join('');
    }

    function formatDate(iso, withTime = false) {
      const d = new Date(iso);
      if (isNaN(d.getTime())) return '';
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      if (!withTime) return `${y}. ${m}. ${day}`;
      const hh = String(d.getHours()).padStart(2, '0');
      const mm = String(d.getMinutes()).padStart(2, '0');
      return `${y}. ${m}. ${day} ${hh}:${mm}`;
    }

    function showToast(msg, isError = false) {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      el.className = 'toast' + (isError ? ' error' : '');
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s';
        setTimeout(() => el.remove(), 250);
      }, 2600);
    }

    function openConfirm(title, msg, onConfirm) {
      const modal = document.getElementById('confirm-modal');
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-msg').textContent = msg;
      const close = () => modal.classList.remove('open');
      document.getElementById('confirm-cancel').onclick = close;
      document.getElementById('confirm-ok').onclick = () => {
        close();
        onConfirm();
      };
      modal.classList.add('open');
    }

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        document.getElementById('confirm-modal').classList.remove('open');
        closeEditor();
        closeDetail();
      }
    });
  </script>
</body>
</html>
