import React, { useState, useMemo, useRef } from 'react';

// ---------------------------------------------------------
// API 相關設定：Anthropic Claude API
// 在 StackBlitz 中，請將您的 API Key 設定為環境變數：
//   VITE_ANTHROPIC_API_KEY=sk-ant-...
// 或直接將 key 填入下方字串（僅限本地開發，請勿提交至 Git）
// ---------------------------------------------------------
const ANTHROPIC_API_KEY = import.meta.env.VITE_ANTHROPIC_API_KEY || '';

const callClaude = async (userPrompt: string, systemInstruction: string): Promise<string> => {
  if (!ANTHROPIC_API_KEY) {
    throw new Error(
      '找不到 Anthropic API Key。\n請在 StackBlitz 專案設定中新增環境變數：\nVITE_ANTHROPIC_API_KEY=sk-ant-xxxxxxxx'
    );
  }

  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01',
      'anthropic-dangerous-direct-browser-access': 'true',
    },
    body: JSON.stringify({
      model: 'claude-sonnet-4-6',
      max_tokens: 2048,
      system: systemInstruction,
      messages: [{ role: 'user', content: userPrompt }],
    }),
  });

  if (!response.ok) {
    const err = await response.json().catch(() => ({}));
    throw new Error(`API 錯誤 ${response.status}: ${(err as any)?.error?.message || response.statusText}`);
  }

  const data = await response.json();
  return data.content?.[0]?.text || '無效的回應內容。';
};

// ---------------------------------------------------------
// 輔助數學函數
// ---------------------------------------------------------
const getDiff = (a1: number, a2: number): number => {
  let d = Math.abs((a1 - a2) % 360);
  if (d > 180) d = 360 - d;
  return d;
};

interface BezierPoint {
  x: number;
  y: number;
  nx: number;
  ny: number;
  inwardNormalA: number;
}

function getCubicBezier(
  t: number,
  p0: { x: number; y: number },
  p1: { x: number; y: number },
  p2: { x: number; y: number },
  p3: { x: number; y: number }
): BezierPoint {
  const mt = 1 - t;
  const mt2 = mt * mt;
  const t2 = t * t;

  const x = mt2 * mt * p0.x + 3 * mt2 * t * p1.x + 3 * mt * t2 * p2.x + t2 * t * p3.x;
  const y = mt2 * mt * p0.y + 3 * mt2 * t * p1.y + 3 * mt * t2 * p2.y + t2 * t * p3.y;

  const dx = 3 * mt2 * (p1.x - p0.x) + 6 * mt * t * (p2.x - p1.x) + 3 * t2 * (p3.x - p2.x);
  const dy = 3 * mt2 * (p1.y - p0.y) + 6 * mt * t * (p2.y - p1.y) + 3 * t2 * (p3.y - p2.y);

  let nx = -dy;
  let ny = dx;
  const len = Math.sqrt(nx * nx + ny * ny);
  nx /= len;
  ny /= len;

  const outwardNormalA = Math.atan2(ny, nx) * (180 / Math.PI);
  const inwardNormalA = outwardNormalA + 180;

  return { x, y, nx, ny, inwardNormalA };
}

// ---------------------------------------------------------
// 主應用程式元件
// ---------------------------------------------------------
export default function App() {
  const [position, setPosition] = useState(25);
  const [pitchAdjust, setPitchAdjust] = useState(0);
  const [basePosture, setBasePosture] = useState<'roll180' | 'front'>('roll180');

  // AI 報告狀態
  const [isGenerating, setIsGenerating] = useState(false);
  const [aiReport, setAiReport] = useState('');
  const [showModal, setShowModal] = useState(false);
  const [copySuccess, setCopySuccess] = useState(false);

  const curve = useMemo(
    () => ({
      p0: { x: 150, y: 100 },
      p1: { x: 150, y: 350 },
      p2: { x: 300, y: 450 },
      p3: { x: 700, y: 450 },
    }),
    []
  );

  const t = position / 100;
  const currentPos = getCubicBezier(t, curve.p0, curve.p1, curve.p2, curve.p3);
  const aheadPosFront = getCubicBezier(Math.min(1, t + 0.15), curve.p0, curve.p1, curve.p2, curve.p3);
  const aheadPosJet = getCubicBezier(Math.min(1, t + 0.08), curve.p0, curve.p1, curve.p2, curve.p3);

  const ROV_OFFSET = 70;
  const DVL_LIMIT = 35;
  const JET_MOUNT_ANGLE = -30;

  const rovX = currentPos.x + currentPos.nx * ROV_OFFSET;
  const rovY = currentPos.y + currentPos.ny * ROV_OFFSET;

  let baseRovAngle = 0;
  if (basePosture === 'roll180') {
    baseRovAngle = currentPos.inwardNormalA + 90;
  } else if (basePosture === 'front') {
    baseRovAngle = currentPos.inwardNormalA;
  }

  const finalRovAngle = baseRovAngle + pitchAdjust;
  const frontBeamAngle = finalRovAngle;
  const bottomBeamAngle = finalRovAngle - 90;
  const jetBeamAngle = finalRovAngle + JET_MOUNT_ANGLE;

  const frontIncidence = getDiff(frontBeamAngle, aheadPosFront.inwardNormalA);
  const bottomIncidence = getDiff(bottomBeamAngle, currentPos.inwardNormalA);
  const jetIncidence = getDiff(jetBeamAngle, aheadPosJet.inwardNormalA);

  const frontValid = frontIncidence <= DVL_LIMIT;
  const bottomValid = bottomIncidence <= DVL_LIMIT;
  const jetOptimal = jetIncidence >= 15 && jetIncidence <= 60;

  // ---------------------------------------------------------
  // 處理 AI 報告生成
  // ---------------------------------------------------------
  const handleGenerateReport = async () => {
    setIsGenerating(true);
    setShowModal(true);
    setAiReport('');
    setCopySuccess(false);

    const systemInstruction = `
      您是一位資深的海事機器人工程師與技術撰稿人。
      您的任務是根據提供的 ROV 模擬遙測數據，為原廠設備製造商 (OEM - QYSEA) 撰寫一份專業的雙語 (英文與繁體中文) 技術異常報告。
      請聚焦於 FIFISH X1 在曲面上航行時所面臨的幾何物理衝突：DVL 聲學反射失效 與 水柱打擊角度偏離 的取捨問題。
      語氣必須專業、客觀且具建設性，並要求原廠提出軟體(自動俯仰演算法)或硬體(活動雲台)的解決方案。
      請使用 Markdown 格式輸出。
    `;

    const userPrompt = `
      請根據當前 ROV 模擬器的精確物理狀態，撰寫技術報告：
      - 船體位置：${position}% (0=垂直面, 100=平坦龍骨)
      - 基礎作業姿態：${basePosture === 'roll180' ? '底部貼壁 (Roll 180)' : '正面貼壁 (Pitch 90)'}
      - 手動俯仰補償角：${pitchAdjust}°
      - 前方 DVL 入射角：${frontIncidence.toFixed(1)}° (有效追蹤：${frontValid ? '是' : '否'})
      - 底部 DVL 入射角：${bottomIncidence.toFixed(1)}° (有效追蹤：${bottomValid ? '是' : '否'})
      - 空化水柱打擊入射角：${jetIncidence.toFixed(1)}° (最佳打擊範圍：${jetOptimal ? '是' : '否'})

      請在報告中指出，依據上述數據，當前姿態是否導致感測器盲區或打擊失效，並明確指出此物理衝突為何使得「全自動化」無法實現。
      請使用 Markdown 格式。
    `;

    try {
      const response = await callClaude(userPrompt, systemInstruction);
      setAiReport(response);
    } catch (error: any) {
      setAiReport(`生成報告時發生錯誤：\n\n${error.message}`);
    } finally {
      setIsGenerating(false);
    }
  };

  const handleCopyText = () => {
    navigator.clipboard.writeText(aiReport).then(() => {
      setCopySuccess(true);
      setTimeout(() => setCopySuccess(false), 2000);
    });
  };

  return (
    <div className="w-full min-h-screen bg-slate-900 text-slate-100 p-6 font-sans flex flex-col relative">
      <div className="max-w-6xl mx-auto w-full">
        <header className="mb-6 border-b border-slate-700 pb-4">
          <h1 className="text-2xl font-bold text-cyan-400">FIFISH X1 6DoF 姿態與感測器追蹤盲區模擬儀</h1>
          <p className="text-slate-400 mt-2 text-sm leading-relaxed">
            透過此介面可向原廠展示 ROV 於大曲率船體航行時的幾何衝突。調整物理參數後，可使用 AI 工具直接生成原廠提報文件。
          </p>
        </header>

        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          {/* 左側控制面板 */}
          <div className="bg-slate-800 rounded-xl p-6 shadow-xl border border-slate-700 flex flex-col gap-6 relative">
            <div>
              <h2 className="text-lg font-semibold mb-4 text-white flex items-center gap-2">
                <svg className="w-5 h-5 text-cyan-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4" />
                </svg>
                6自由度 (6 DoF) 操控台
              </h2>

              <div className="mb-6">
                <div className="flex justify-between mb-2">
                  <label className="text-sm text-slate-300">設定基礎作業姿態 (Base Posture)</label>
                </div>
                <div className="flex flex-col gap-2">
                  <button
                    onClick={() => { setBasePosture('roll180'); setPitchAdjust(0); }}
                    className={`px-4 py-3 rounded text-sm font-medium text-left transition-colors border ${basePosture === 'roll180' ? 'bg-cyan-900/50 border-cyan-500 text-cyan-100' : 'bg-slate-700/50 border-slate-600 text-slate-400 hover:bg-slate-700'}`}
                  >
                    <div className="font-bold mb-1">【底部貼壁】(Roll 180)</div>
                    <div className="text-xs opacity-80">ROV 物理底部正對船體。水柱沿表面向前打擊。</div>
                  </button>
                  <button
                    onClick={() => { setBasePosture('front'); setPitchAdjust(0); }}
                    className={`px-4 py-3 rounded text-sm font-medium text-left transition-colors border ${basePosture === 'front' ? 'bg-cyan-900/50 border-cyan-500 text-cyan-100' : 'bg-slate-700/50 border-slate-600 text-slate-400 hover:bg-slate-700'}`}
                  >
                    <div className="font-bold mb-1">【正面朝向船體】(Pitch 90)</div>
                    <div className="text-xs opacity-80">ROV 鏡頭與正面直視船體。水柱直接下衝打擊。</div>
                  </button>
                </div>
              </div>

              <div className="mb-6">
                <div className="flex justify-between mb-2">
                  <label className="text-sm text-slate-300">沿表面位置 (Surface Position)</label>
                  <span className="text-cyan-400 font-mono">{position}%</span>
                </div>
                <input
                  type="range" min="0" max="100" value={position}
                  onChange={(e) => setPosition(parseInt(e.target.value))}
                  className="w-full accent-cyan-500"
                />
                <div className="flex justify-between text-xs text-slate-500 mt-1">
                  <span>垂直面</span>
                  <span>大曲率盲區</span>
                  <span>平坦船底</span>
                </div>
              </div>

              <div className="mb-6">
                <div className="flex justify-between mb-2">
                  <label className="text-sm text-slate-300">手動俯仰微調 (Pitch Adjust)</label>
                  <span className="text-emerald-400 font-mono">{pitchAdjust > 0 ? '+' : ''}{pitchAdjust}°</span>
                </div>
                <input
                  type="range" min="-90" max="90" value={pitchAdjust}
                  onChange={(e) => setPitchAdjust(parseInt(e.target.value))}
                  className="w-full accent-emerald-500"
                />
                <p className="text-xs text-slate-400 mt-2 leading-relaxed">
                  * 模擬操作員為了讓兩個 DVL 同時取得表面反射，而手動強行改變 ROV 俯仰角的妥協操作。
                </p>
              </div>
            </div>

            <div className="bg-slate-900 rounded-lg p-4 border border-slate-700">
              <h3 className="text-sm font-bold text-slate-300 mb-3 border-b border-slate-700 pb-2">感測器與水柱狀態</h3>
              <div className="space-y-3 mb-4">
                <div className="flex justify-between items-center">
                  <span className="text-xs text-slate-400">前方 DVL (Front DVL)</span>
                  <span className={`text-xs font-bold px-2 py-1 rounded ${frontValid ? 'bg-emerald-500/20 text-emerald-400' : 'bg-rose-500/20 text-rose-400'}`}>
                    {frontValid ? '鎖定' : '發散失效'}
                    <span className="ml-2 font-mono">{frontIncidence.toFixed(1)}°</span>
                  </span>
                </div>
                <div className="flex justify-between items-center">
                  <span className="text-xs text-slate-400">底部 DVL (Bottom DVL)</span>
                  <span className={`text-xs font-bold px-2 py-1 rounded ${bottomValid ? 'bg-emerald-500/20 text-emerald-400' : 'bg-rose-500/20 text-rose-400'}`}>
                    {bottomValid ? '鎖定' : '發散失效'}
                    <span className="ml-2 font-mono">{bottomIncidence.toFixed(1)}°</span>
                  </span>
                </div>
                <div className="flex justify-between items-center">
                  <span className="text-xs text-slate-400">空化水柱 (Water Jet)</span>
                  <span className={`text-xs font-bold px-2 py-1 rounded ${jetOptimal ? 'bg-amber-500/20 text-amber-400' : 'bg-rose-500/20 text-rose-400'}`}>
                    {jetOptimal ? '有效打擊' : '角度偏離'}
                    <span className="ml-2 font-mono">{jetIncidence.toFixed(1)}°</span>
                  </span>
                </div>
              </div>

              {/* Claude AI 分析按鈕 */}
              <button
                onClick={handleGenerateReport}
                disabled={isGenerating}
                className="w-full mt-2 py-3 rounded-lg font-bold text-sm bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 text-white hover:from-indigo-400 hover:to-pink-400 transition-all flex items-center justify-center gap-2 shadow-lg disabled:opacity-50"
              >
                ✨ {isGenerating ? 'AI 分析生成中...' : 'AI 智能原廠技術報告生成'}
              </button>
            </div>
          </div>

          {/* 右側視覺化畫布 */}
          <div className="lg:col-span-2 bg-[#081b29] rounded-xl overflow-hidden shadow-xl border border-slate-700 relative">
            <div className="absolute top-4 right-4 bg-slate-900/80 p-3 rounded-lg border border-slate-700 backdrop-blur text-xs flex flex-col gap-2 z-10">
              <div className="font-bold text-slate-300 border-b border-slate-700 pb-1 mb-1">環境圖例</div>
              <div className="flex items-center gap-2"><div className="w-3 h-3 bg-slate-600 rounded-sm"></div>船體內部 (Solid Hull)</div>
              <div className="flex items-center gap-2"><div className="w-3 h-3 bg-[#081b29] border border-slate-600 rounded-sm"></div>外部水域 (Water)</div>
              <div className="flex items-center gap-2 mt-1"><div className="w-3 h-3 border-2 border-rose-500 rounded-full"></div>船體表面 (Surface)</div>
              <div className="flex items-center gap-2"><div className="w-3 h-3 bg-emerald-400 opacity-60"></div>聲波反射成功</div>
              <div className="flex items-center gap-2"><div className="w-3 h-3 bg-rose-500 opacity-60"></div>聲波散射失效</div>
            </div>

            <svg viewBox="0 0 800 600" className="w-full h-full min-h-[400px]">
              <defs>
                <pattern id="hullSolid" width="20" height="20" patternUnits="userSpaceOnUse">
                  <rect width="20" height="20" fill="#334155" />
                  <path d="M 20 0 L 0 20 M 0 0 L 20 20" stroke="#475569" strokeWidth="0.5" opacity="0.5" />
                </pattern>
                <pattern id="waterGrid" width="40" height="40" patternUnits="userSpaceOnUse">
                  <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#1e3a8a" strokeWidth="0.5" opacity="0.3" />
                </pattern>
              </defs>

              <rect width="100%" height="100%" fill="url(#waterGrid)" />

              {/* 船體實體 */}
              <path
                d={`M 150 0 L 800 0 L 800 450 L ${curve.p3.x} ${curve.p3.y} C ${curve.p2.x} ${curve.p2.y}, ${curve.p1.x} ${curve.p1.y}, ${curve.p0.x} ${curve.p0.y} L 150 0 Z`}
                fill="url(#hullSolid)"
              />
              <path
                d={`M ${curve.p0.x} ${curve.p0.y} C ${curve.p1.x} ${curve.p1.y}, ${curve.p2.x} ${curve.p2.y}, ${curve.p3.x} ${curve.p3.y}`}
                fill="none" stroke="#ef4444" strokeWidth="4"
              />

              <text x="350" y="80" fill="#94a3b8" fontSize="24" fontWeight="bold" opacity="0.6" letterSpacing="4">SHIP HULL (INSIDE)</text>

              {/* ROV */}
              <g transform={`translate(${rovX}, ${rovY}) rotate(${finalRovAngle})`}>
                {/* 光束 */}
                <path d="M 30 0 L 150 -30 L 150 30 Z" fill={frontValid ? "#10b981" : "#f43f5e"} opacity="0.3" />
                <path d="M 0 -15 L -40 -120 L 40 -120 Z" fill={bottomValid ? "#10b981" : "#f43f5e"} opacity="0.3" />

                {/* 水柱 */}
                <g transform={`translate(30, -5) rotate(${JET_MOUNT_ANGLE})`}>
                  <polygon points="0,0 120,-15 120,15" fill="#3b82f6" opacity="0.2" />
                  <line x1="0" y1="0" x2="120" y2="0" stroke="#60a5fa" strokeWidth="3" strokeDasharray="6,4" />
                </g>

                {/* 機身 */}
                <rect x="-30" y="-15" width="60" height="30" rx="4" fill="#f59e0b" stroke="#b45309" strokeWidth="2" />
                <rect x="-30" y="-15" width="60" height="8" fill="#1e293b" />
                <text x="0" y="-20" fill="#94a3b8" fontSize="10" fontWeight="bold" textAnchor="middle" transform="rotate(180, 0, -20)">BOTTOM</text>
                <rect x="22" y="-15" width="8" height="30" fill="#cbd5e1" />
                <text x="35" y="0" fill="#0f172a" fontSize="10" fontWeight="bold" textAnchor="middle" transform="rotate(90, 35, 0)">FRONT</text>
                <path d="M 28 -2 L 35 -2 L 32 -8 Z" fill="#475569" />
                <circle cx="30" cy="5" r="3" fill="#ef4444" />
                <circle cx="0" cy="-15" r="3" fill="#ef4444" />
              </g>

              {/* 法向量 */}
              <g transform={`translate(${currentPos.x}, ${currentPos.y})`}>
                <circle cx="0" cy="0" r="4" fill="#ec4899" />
                <line
                  x1="0" y1="0"
                  x2={Math.cos(currentPos.inwardNormalA * Math.PI / 180) * 50}
                  y2={Math.sin(currentPos.inwardNormalA * Math.PI / 180) * 50}
                  stroke="#ec4899" strokeWidth="2" strokeDasharray="4,4"
                />
              </g>
            </svg>
          </div>
        </div>
      </div>

      {/* AI 報告 Modal */}
      {showModal && (
        <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/60 backdrop-blur-sm p-4">
          <div className="bg-slate-800 border border-slate-600 rounded-2xl w-full max-w-4xl max-h-[90vh] flex flex-col shadow-2xl">
            <div className="p-4 border-b border-slate-700 flex justify-between items-center bg-slate-900 rounded-t-2xl">
              <h3 className="text-xl font-bold text-white flex items-center gap-2">
                ✨ Claude AI 技術分析報告
              </h3>
              <button onClick={() => setShowModal(false)} className="text-slate-400 hover:text-white transition">
                <svg className="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
                </svg>
              </button>
            </div>

            <div className="p-6 overflow-y-auto flex-1 font-mono text-sm text-slate-300 whitespace-pre-wrap leading-relaxed">
              {isGenerating ? (
                <div className="flex flex-col items-center justify-center h-48 gap-4">
                  <div className="w-10 h-10 border-4 border-cyan-500 border-t-transparent rounded-full animate-spin"></div>
                  <p className="text-cyan-400">正在分析物理參數與感測器狀態，撰寫雙語工程報告中...</p>
                </div>
              ) : (
                aiReport
              )}
            </div>

            <div className="p-4 border-t border-slate-700 bg-slate-900 rounded-b-2xl flex justify-end gap-3">
              <button
                onClick={() => setShowModal(false)}
                className="px-5 py-2 rounded-lg text-sm font-medium text-slate-300 hover:bg-slate-700 transition"
              >
                關閉 (Close)
              </button>
              <button
                onClick={handleCopyText}
                disabled={isGenerating}
                className="px-5 py-2 rounded-lg text-sm font-bold bg-cyan-600 text-white hover:bg-cyan-500 transition disabled:opacity-50 flex items-center gap-2"
              >
                {copySuccess ? (
                  <>
                    <svg className="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M5 13l4 4L19 7" /></svg>
                    已複製！
                  </>
                ) : (
                  <>
                    <svg className="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" /></svg>
                    複製全文 (Copy)
                  </>
                )}
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
