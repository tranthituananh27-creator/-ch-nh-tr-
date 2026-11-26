```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Luyện Thi Chính Trị - Định Dạng Đúng/Sai THPTQG</title>
  <!-- Tải Tailwind CSS qua CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Tải Font Be Vietnam Pro & Inter để hiển thị tiếng Việt sắc nét -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Be Vietnam Pro"', 'Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#eff6ff',
              100: '#dbeafe',
              200: '#bfdbfe',
              500: '#2563eb',
              600: '#1d4ed8',
              700: '#1e40af',
              800: '#1e3a8a',
            },
          },
          boxShadow: {
            card: '0 4px 20px -2px rgba(15, 23, 42, 0.06), 0 1px 3px 0 rgba(15, 23, 42, 0.04)',
            float: '0 10px 25px -5px rgba(30, 58, 138, 0.12)',
          },
        },
      },
    };
  </script>

  <style>
    /* Tùy chỉnh mượt mà cho cuộn trang và thanh cuộn */
    html {
      scroll-behavior: smooth;
    }

    body {
      background-color: #f8fafc;
      color: #0f172a;
      overflow-x: hidden;
    }

    .question-anchor {
      scroll-margin-top: 92px;
    }

    /* Hiệu ứng chuyển tiếp nhẹ cho nút chọn Đúng / Sai */
    .tf-btn {
      transition: all 0.16s cubic-bezier(0.4, 0, 0.2, 1);
      min-height: 40px;
    }

    .tf-btn:active {
      transform: scale(0.97);
    }

    /* Tùy chỉnh thanh cuộn gọn gàng */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }

    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }

    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }

    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-slate-50 text-slate-800 antialiased">

  <!-- Thanh tiêu đề trên cùng (Header) -->
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8 py-3">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
        <!-- Tên ứng dụng & mô tả -->
        <div class="flex items-start sm:items-center gap-3">
          <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-gradient-to-br from-brand-700 to-brand-500 text-white flex items-center justify-center font-extrabold text-base sm:text-lg shadow-sm shrink-0">
            CT
          </div>
          <div>
            <div class="flex flex-wrap items-center gap-2">
              <h1 class="text-base sm:text-xl font-extrabold tracking-tight text-slate-900">
                Luyện Thi Chính Trị - Định Dạng Đúng/Sai THPTQG
              </h1>
              <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-brand-50 text-brand-700 border border-brand-200">
                Chuẩn 2025 • 20 Câu
              </span>
            </div>
            <p class="text-xs sm:text-sm text-slate-500 mt-0.5">
              Ngân hàng 140 câu hỏi từ tài liệu ôn tập Chính trị (Lần 1: Bài 2–5 &amp; Lần 2: Bài 7–10)
            </p>
          </div>
        </div>

        <!-- Cụm nút thao tác chính -->
        <div class="flex flex-wrap items-center gap-2">
          <button
            id="btnShuffle80"
            type="button"
            onclick="generateExam('pool80')"
            class="inline-flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-300 transition cursor-pointer"
            title="Chọn ngẫu nhiên 20 câu từ 80 câu hỏi đầu tiên trong tài liệu"
          >
            <span>🎲</span>
            <span>Xáo trộn 20 câu (từ 80 câu)</span>
          </button>

          <button
            id="btnNewExam"
            type="button"
            onclick="generateExam(currentPoolMode)"
            class="inline-flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white hover:bg-slate-100 text-slate-700 border border-slate-300 transition cursor-pointer"
            title="Tạo đề mới và đảo ngẫu nhiên thứ tự câu hỏi cũng như các ý a, b, c, d"
          >
            <span>🔄</span>
            <span>Xáo trộn đề mới / Làm lại</span>
          </button>

          <button
            id="btnSubmitTop"
            type="button"
            onclick="handleSubmitClick()"
            class="inline-flex items-center justify-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-brand-600 hover:bg-brand-700 text-white shadow-sm transition cursor-pointer"
          >
            <span>✅</span>
            <span>Nộp bài</span>
          </button>
        </div>
      </div>

      <!-- Thanh chọn phạm vi ngân hàng câu hỏi & trạng thái nhanh -->
      <div class="mt-3 pt-2.5 border-t border-slate-100 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 text-xs sm:text-sm">
        <div class="flex flex-wrap items-center gap-2">
          <span class="font-medium text-slate-600">Nguồn câu hỏi:</span>
          <button
            id="scopePool80Btn"
            type="button"
            onclick="generateExam('pool80')"
            class="px-3 py-1 rounded-lg font-medium border transition cursor-pointer"
          >
            80 câu đầu (Câu 1–80)
          </button>
          <button
            id="scopeAll140Btn"
            type="button"
            onclick="generateExam('all140')"
            class="px-3 py-1 rounded-lg font-medium border transition cursor-pointer"
          >
            Toàn bộ 140 câu (Lần 1 &amp; Lần 2)
          </button>
        </div>

        <div class="flex items-center justify-between sm:justify-end gap-3 sm:gap-4 text-slate-600">
          <span id="examScopeLabel" class="font-medium text-brand-700">Đang chọn ngẫu nhiên 20 câu từ 80 câu đầu</span>
          <span id="saveStatusBadge" class="hidden sm:inline-flex items-center gap-1 text-xs font-medium text-emerald-700 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full">
            ● Đã lưu tự động
          </span>
          <span id="answeredCounter" class="font-bold text-slate-800 bg-slate-100 px-2.5 py-1 rounded-lg">
            Đã làm đủ: 0/20 câu
          </span>
        </div>
      </div>
    </div>
  </header>

  <!-- Nội dung chính -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 lg:px-8 py-6">
    <!-- Thẻ giới thiệu trang web luyện thi trực tuyến có thể chia sẻ -->
    <section aria-label="Giới thiệu trang luyện thi trực tuyến" class="mb-6 bg-gradient-to-r from-brand-800 via-brand-700 to-brand-600 text-white rounded-2xl p-4 sm:p-5 shadow-card">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
        <div class="space-y-1">
          <div class="inline-flex items-center gap-2 px-2.5 py-0.5 rounded-full bg-white/15 text-xs font-semibold">
            <span>🌐 Trang luyện thi trực tuyến độc lập</span>
            <span>•</span>
            <span>Mỗi người làm một đề xáo trộn riêng</span>
          </div>
          <h2 class="text-base sm:text-lg font-extrabold tracking-tight">
            Sẵn sàng chia sẻ đường link cho bạn bè cùng ôn tập Chính trị (Lần 1 &amp; Lần 2)
          </h2>
          <p class="text-xs sm:text-sm text-blue-100 leading-relaxed">
            Dữ liệu chấm điểm và tiến độ làm bài lưu trực tiếp trên trình duyệt của từng người dùng. Bạn có thể sao chép địa chỉ trang hiện tại để gửi chia sẻ ngay.
          </p>
        </div>

        <div class="flex flex-wrap items-center gap-2 shrink-0">
          <button
            id="btnCopyShareLink"
            type="button"
            onclick="copyCurrentPageLink()"
            class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-white text-brand-800 hover:bg-blue-50 transition cursor-pointer shadow-sm"
          >
            <span>🔗</span>
            <span id="copyShareLinkText">Sao chép link chia sẻ</span>
          </button>
          <button
            type="button"
            onclick="resetCurrentAnswersOnly()"
            class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white/15 hover:bg-white/25 text-white border border-white/25 transition cursor-pointer"
            title="Xóa toàn bộ lựa chọn hiện tại trên đề này để làm lại từ đầu"
          >
            <span>🧹</span>
            <span>Xóa lựa chọn / Làm lại đề này</span>
          </button>
        </div>
      </div>
    </section>

    <!-- Bảng thông báo / xác nhận / kết quả sau khi nộp bài -->
    <div id="feedbackBanner" class="hidden mb-6"></div>
    <div id="resultSummaryCard" class="hidden mb-6"></div>

    <!-- Bố cục 2 cột trên màn hình lớn: bên trái là danh sách 20 câu hỏi, bên phải là bảng điều hướng -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      <!-- Cột danh sách câu hỏi (8/12 cột) -->
      <section id="questionsContainer" class="lg:col-span-8 space-y-5" aria-label="Danh sách 20 câu hỏi trắc nghiệm Đúng Sai">
        <!-- Các thẻ câu hỏi sẽ được render tự động bằng JavaScript -->
      </section>

      <!-- Cột bảng điều hướng & hướng dẫn chấm điểm (4/12 cột) -->
      <aside class="lg:col-span-4 lg:sticky lg:top-[116px] space-y-4">
        <div class="bg-white rounded-2xl border border-slate-200 shadow-card p-4 sm:p-5">
          <div class="flex items-center justify-between gap-2 mb-2.5">
            <h2 class="text-sm sm:text-base font-bold text-slate-900">
              Bảng điều hướng câu hỏi
            </h2>
            <span id="navProgressText" class="text-xs font-semibold text-brand-700 bg-brand-50 px-2.5 py-1 rounded-full shrink-0">
              0 / 20 đủ ý
            </span>
          </div>

          <!-- Bộ chuyển đổi chế độ xem nhanh 1-10 hoặc toàn bộ 20 câu -->
          <div class="flex items-center gap-1.5 mb-3 bg-slate-100 p-1 rounded-xl text-xs">
            <button
              id="navModeAllBtn"
              type="button"
              onclick="setNavViewMode('all')"
              class="flex-1 py-1.5 px-2.5 rounded-lg font-semibold transition cursor-pointer"
            >
              Tất cả (1–20)
            </button>
            <button
              id="navMode1to10Btn"
              type="button"
              onclick="setNavViewMode('1to10')"
              class="flex-1 py-1.5 px-2.5 rounded-lg font-semibold transition cursor-pointer"
            >
              Nhanh (1–10)
            </button>
          </div>

          <!-- Lưới 10 cột để hàng 1 hiển thị rõ ràng từ 1 đến 10 và hàng 2 từ 11 đến 20 -->
          <div id="questionNavGrid" class="grid grid-cols-10 gap-1.5 sm:gap-2 mb-4" role="navigation" aria-label="Điều hướng nhanh câu hỏi">
            <!-- Các ô số câu 1..20 sẽ được render bằng JavaScript -->
          </div>

          <!-- Chú thích trạng thái -->
          <div class="grid grid-cols-3 gap-2 text-xs text-slate-600 pt-3 border-t border-slate-100">
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-emerald-600 inline-block shrink-0"></span>
              <span>Đủ 4/4 ý</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-amber-400 inline-block shrink-0"></span>
              <span>Làm dở</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-slate-100 border border-slate-300 inline-block shrink-0"></span>
              <span>Chưa làm</span>
            </div>
          </div>

          <!-- Nút nộp bài trong bảng điều hướng -->
          <div class="mt-4 pt-4 border-t border-slate-100 flex flex-col gap-2">
            <button
              id="btnSubmitSidebar"
              type="button"
              onclick="handleSubmitClick()"
              class="w-full py-2.5 px-4 rounded-xl font-bold text-sm bg-brand-600 hover:bg-brand-700 text-white shadow-sm transition cursor-pointer"
            >
              Nộp bài &amp; Xem đáp án chi tiết
            </button>
            <button
              type="button"
              onclick="generateExam(currentPoolMode)"
              class="w-full py-2 px-4 rounded-xl font-semibold text-xs sm:text-sm bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer"
            >
              Xáo trộn đề mới / Làm lại
            </button>
          </div>
        </div>

        <!-- Thẻ quy tắc tính điểm chuẩn THPTQG -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-card p-4 sm:p-5">
          <h3 class="text-sm font-bold text-slate-900 mb-2.5 flex items-center gap-2">
            <span class="w-2 h-2 rounded-full bg-brand-600"></span>
            Cách tính điểm chuẩn THPTQG (từ 2025)
          </h3>
          <p class="text-xs text-slate-600 leading-relaxed mb-3">
            Mỗi câu gồm 4 ý nhận định (a, b, c, d). Số ý trả lời đúng trong mỗi câu tương ứng mức điểm:
          </p>
          <ul class="space-y-1.5 text-xs text-slate-700">
            <li class="flex items-center justify-between bg-slate-50 px-3 py-1.5 rounded-lg">
              <span>Đúng <strong>1/4</strong> ý</span>
              <span class="font-bold text-brand-700">0,1 điểm</span>
            </li>
            <li class="flex items-center justify-between bg-slate-50 px-3 py-1.5 rounded-lg">
              <span>Đúng <strong>2/4</strong> ý</span>
              <span class="font-bold text-brand-700">0,25 điểm</span>
            </li>
            <li class="flex items-center justify-between bg-slate-50 px-3 py-1.5 rounded-lg">
              <span>Đúng <strong>3/4</strong> ý</span>
              <span class="font-bold text-brand-700">0,5 điểm</span>
            </li>
            <li class="flex items-center justify-between bg-slate-50 px-3 py-1.5 rounded-lg">
              <span>Đúng <strong>4/4</strong> ý</span>
              <span class="font-bold text-emerald-700">1,0 điểm</span>
            </li>
            <li class="flex items-center justify-between bg-slate-50 px-3 py-1.5 rounded-lg">
              <span>Đúng <strong>0/4</strong> ý</span>
              <span class="font-bold text-slate-500">0 điểm</span>
            </li>
          </ul>
          <p class="text-[11px] text-slate-500 mt-3 leading-relaxed">
            * Đề thi gồm 20 câu (tối đa 20,0 điểm thô). Hệ thống hiển thị cả điểm đạt được trên thang 10 (<code class="font-semibold">Điểm thô ÷ 2</code>) và điểm thành phần từng câu.
          </p>
        </div>
      </aside>
    </div>
  </main>

  <!-- Chân trang (Footer) -->
  <footer class="bg-white border-t border-slate-200 mt-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
      <p>Ứng dụng luyện tập trắc nghiệm Đúng/Sai môn Chính trị — Dữ liệu biên soạn bám sát tài liệu 140 câu hỏi (Lần 1 &amp; Lần 2).</p>
      <p class="font-medium text-slate-600">Tự động xáo trộn câu hỏi &amp; phương án mỗi lần làm bài</p>
    </div>
  </footer>

  <script>
    /**
     * =========================================================================
     * NGÂN HÀNG DỮ LIỆU 140 CÂU HỎI CHÍNH TRỊ (ĐỊNH DẠNG ĐÚNG/SAI THPTQG)
     * Biên soạn trực tiếp từ tài liệu đính kèm:
     * - Phần I: Ôn tập kiểm tra chính trị lần 1 (Câu 1 - Câu 70, Bài 2 đến Bài 5)
     * - Phần II: Nội dung ôn thi chính trị lần 2 (Câu 71 - Câu 140, Bài 7 đến Bài 10)
     * Mỗi phần tử gồm:
     *   id: số thứ tự gốc (1..140)
     *   section: nhãn phần/bài học
     *   stem: câu dẫn chủ đề
     *   statements: mảng 4 ý nhận định [{ key, text, isTrue, explanation }]
     * =========================================================================
     */
    const QUESTION_BANK = [
      // --- PHẦN I: ÔN TẬP KIỂM TRA CHÍNH TRỊ LẦN 1 (CÂU 1 - 70) ---
      {
        id: 1,
        section: "Lần 1 - Bài 2",
        stem: "Về mục tiêu của các thế lực thù địch thực hiện chiến lược “Diễn biến hòa bình” (DBHB) chống phá cách mạng Việt Nam theo nội dung ôn tập Bài 2:",
        statements: [
          {
            key: "a",
            text: "Mục tiêu cốt lõi của các thế lực thù địch khi thực hiện “DBHB” là xóa bỏ vai trò lãnh đạo của Đảng và xóa bỏ chế độ xã hội chủ nghĩa ở Việt Nam.",
            isTrue: true,
            explanation: "Đúng. Theo Câu 1 (Lần 1 - Bài 2), mục tiêu của các thế lực thù địch thực hiện “DBHB” là xóa bỏ vai trò lãnh đạo của Đảng, xóa bỏ chế độ XHCN."
          },
          {
            key: "b",
            text: "Chiến lược “DBHB” nhằm chuyển hóa nước ta phát triển theo con đường tư bản chủ nghĩa và làm suy yếu nền tảng chính trị xã hội.",
            isTrue: true,
            explanation: "Đúng. Xóa bỏ chế độ XHCN và hướng tới chuyển hóa theo quỹ đạo tư bản chủ nghĩa gắn liền với mục tiêu chống phá của “DBHB” trong tài liệu."
          },
          {
            key: "c",
            text: "Mục tiêu của “DBHB” là hỗ trợ Việt Nam củng cố khối đại đoàn kết toàn dân và giữ vững độc lập tự chủ về chính trị.",
            isTrue: false,
            explanation: "Sai. “DBHB” là chiến lược chống phá cách mạng Việt Nam, tìm cách phá hoại sự ổn định chính trị, vai trò lãnh đạo của Đảng và chế độ XHCN."
          },
          {
            key: "d",
            text: "Các thế lực thù địch thực hiện “DBHB” chỉ nhằm thúc đẩy giao lưu kinh tế bình đẳng mà không can thiệp vào chế độ chính trị.",
            isTrue: false,
            explanation: "Sai. Theo tài liệu (Câu 1 - Bài 2), mục tiêu xuyên suốt của “DBHB” là xóa bỏ vai trò lãnh đạo của Đảng và chế độ XHCN."
          }
        ]
      },
      {
        id: 2,
        section: "Lần 1 - Bài 2",
        stem: "Về các hình thức của bạo loạn lật đổ được nêu trong nội dung ôn tập Bài 2:",
        statements: [
          {
            key: "a",
            text: "Bạo loạn lật đổ gồm các hình thức: bạo loạn chính trị, bạo loạn vũ trang và kết hợp bạo loạn chính trị với bạo loạn vũ trang.",
            isTrue: true,
            explanation: "Đúng. Theo Câu 2 (Lần 1 - Bài 2), bạo loạn lật đổ gồm bạo loạn chính trị, bạo loạn vũ trang, kết hợp bạo loạn chính trị với vũ trang."
          },
          {
            key: "b",
            text: "Bạo loạn chính trị và bạo loạn vũ trang có thể diễn ra riêng lẻ hoặc kết hợp với nhau tùy theo tình hình thực tế.",
            isTrue: true,
            explanation: "Đúng. Tài liệu xác định rõ hình thức kết hợp bạo loạn chính trị với vũ trang bên cạnh từng hình thức riêng rẽ."
          },
          {
            key: "c",
            text: "Bạo loạn lật đổ chỉ tồn tại dưới một hình thức duy nhất là biểu tình hòa bình không có tổ chức.",
            isTrue: false,
            explanation: "Sai. Bạo loạn lật đổ là hành động chống phá có tổ chức, bao gồm bạo loạn chính trị, bạo loạn vũ trang hoặc kết hợp cả hai."
          },
          {
            key: "d",
            text: "Trong tài liệu, bạo loạn lật đổ không bao gồm hình thức bạo loạn vũ trang.",
            isTrue: false,
            explanation: "Sai. Bạo loạn vũ trang và kết hợp bạo loạn chính trị với vũ trang là những hình thức được nêu trực tiếp tại Câu 2 (Bài 2)."
          }
        ]
      },
      {
        id: 3,
        section: "Lần 1 - Bài 2",
        stem: "Về giải pháp phòng chống chiến lược “Diễn biến hòa bình”, bạo loạn lật đổ theo nội dung ôn tập Bài 2:",
     
