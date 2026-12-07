# parking-guide
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>빈자리콕 | 주차 안내</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; background: #f3f6fb; color: #17243a; font-family: system-ui, sans-serif; }
    main { max-width: 480px; margin: auto; padding: 24px 16px; }
    h1 { margin: 0; }
    .sub { color: #52627a; }
    .summary { background: #184fc4; color: white; padding: 20px; border-radius: 18px; margin: 20px 0; }
    .summary h2 { margin: 0 0 8px; }
    .summary p { margin: 0; }
    .tabs, .grid { display: grid; gap: 8px; }
    .tabs { grid-template-columns: repeat(3, 1fr); }
    .grid { grid-template-columns: repeat(2, 1fr); }
    button { cursor: pointer; font: inherit; border: 1px solid #cbd5e1; background: white; border-radius: 12px; padding: 12px; }
    button[aria-pressed="true"] { background: #184fc4; color: white; }
    .spot { padding: 14px; border-radius: 12px; background: #e2e8f0; }
    .spot.empty { background: #d4f6e5; color: #07583b; }
    .spot.unknown { background: #fff0c2; color: #754207; }
    #demo { width: 100%; margin-top: 20px; }
  </style>
</head>
<body>
  <main>
    <h1>빈자리콕</h1>
    <p class="sub">층과 자리 번호로 찾는 주차 안내 · 시연용</p>

    <section class="summary" aria-live="polite">
      <h2 id="headline"></h2>
      <p id="summary"></p>
    </section>

    <div class="tabs" id="tabs" aria-label="층 선택"></div>
    <h2 id="floorTitle"></h2>
    <div class="grid" id="spots"></div>
    <button id="demo" type="button">지하 2층 B-12 입차·출차 시연</button>
  </main>

  <script>
    // 주차 상태 예시: empty = 빈자리, occupied = 사용 중, unknown = 확인 불가
    const floors = [
      { name: "지하 1층", spots: [["A-01", "occupied"], ["A-02", "empty"], ["A-03", "unknown"], ["A-04", "occupied"]] },
      { name: "지하 2층", spots: [["B-09", "occupied"], ["B-10", "empty"], ["B-11", "occupied"], ["B-12", "empty"]] },
      { name: "지하 3층", spots: [["C-01", "occupied"], ["C-02", "occupied"], ["C-03", "occupied"], ["C-04", "occupied"]] }
    ];

    const labels = { empty: "비어 있음", occupied: "사용 중", unknown: "확인 불가" };
    let selected = 1;
    const tabs = document.getElementById("tabs");

    floors.forEach((floor, i) => {
      const button = document.createElement("button");
      button.type = "button";
      button.textContent = floor.name;
      button.addEventListener("click", () => {
        selected = i;
        render();
      });
      tabs.append(button);
    });

    function render() {
      const floor = floors[selected];
      const empty = floor.spots.filter(([, state]) => state === "empty");
      const unknown = floor.spots.filter(([, state]) => state === "unknown").length;

      document.getElementById("headline").textContent = empty.length
        ? `${floor.name} · 빈자리 ${empty.length}면`
        : `${floor.name} · ${unknown ? "확인된 빈자리 없음" : "만차"}`;

      document.getElementById("summary").textContent = empty.length
        ? empty.map(([id]) => id).join(", ") + " 비어 있음"
        : unknown ? `확인 불가 ${unknown}면이 있어요.` : "다른 층을 확인해 보세요.";

      document.getElementById("floorTitle").textContent = `${floor.name} 배치도`;
      Array.from(tabs.children).forEach((tab, i) => {
        tab.setAttribute("aria-pressed", String(i === selected));
      });

      const spots = document.getElementById("spots");
      spots.replaceChildren();
      floor.spots.forEach(([id, state]) => {
        const card = document.createElement("div");
        card.className = `spot ${state}`;
        card.textContent = `${id} · ${labels[state]}`;
        spots.append(card);
      });
    }

    document.getElementById("demo").addEventListener("click", () => {
      const spot = floors[1].spots.find(([id]) => id === "B-12");
      spot[1] = spot[1] === "empty" ? "occupied" : "empty";
      selected = 1;
      render();
    });

    render();
  </script>
</body>
</html>
