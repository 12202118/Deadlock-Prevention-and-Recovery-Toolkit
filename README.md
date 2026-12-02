 
Deadlock Prevention and Recovery Toolkit


Student Name	Aditya Narayan 
Registration Number	12202118
Course / Subject	Operating Systems
Teacher  / Department	Jaspreet Kaur (UId : 27403)

1. Project Overview
The Deadlock Prevention and Recovery Toolkit is an interactive, browser-based educational environment built to help students and practitioners explore how operating systems manage contention over shared resources. Rather than relying on static textbook tables alone, learners can load ready-made scenarios or construct custom systems by adjusting the Available, Allocation, Maximum-Claim, and Outstanding-Request matrices and observing what happens step by step.
Under the hood, the application brings together Banker's safety algorithm, a multi-instance deadlock-detection routine, a live resource-allocation graph, a request-validation simulator, and guided recovery demonstrations inside a single interface.
Scope and Real-Time Behaviour: This toolkit runs entirely as a local browser simulation. It does not inspect, monitor, or control real operating-system processes, kernel locks, or hardware devices. Because all state lives in memory on the client side, metrics, graphs, and traces update immediately whenever the user edits a value or triggers an action.

2. Module-Wise Breakdown
The toolkit is organized into nine focused functional modules that work together across the simulation workflow:
Scenario and System Configuration
Provides built-in safe, unsafe, and deadlock presets while letting users pick custom process and resource counts and edit matrix entries directly.
Resource Matrix Manager
Tracks Available, Allocation, Maximum Claim, and Outstanding Request values, automatically computing Need as Maximum minus Allocation.
Banker's Safety Module
Evaluates Work against Need to uncover a safe execution sequence or pinpoints active processes that cannot safely finish.
Deadlock Detection Module
Compares outstanding requests against available units and simulates resource release across finishable processes to flag any remaining deadlocked set.
Resource Allocation Graph
Renders process circles, resource rectangles with instance indicators, allocation edges, and request edges, visually highlighting deadlocked processes.
Request Simulator
Checks incoming requests against remaining Need and Available units, tests tentative allocations with the safety check, and rolls back unsafe grants.
Recovery Centre
Demonstrates how deadlocks can be broken through process termination, checkpoint-style rollback, selective resource preemption, or automatic minimum-allocation victim selection.
Execution Trace and Test Lab
Logs algorithm decisions and state transitions in chronological order while running built-in automated checks across safe, unsafe, deadlock, and recovery cases.
Prevention Learning Panel
Summarizes Mutual Exclusion, Hold and Wait, No Preemption, and Circular Wait alongside practical prevention strategies for breaking each condition.
3. Functionalities
Key capabilities supported by the application include:
•	Preset Scenarios: Load predefined safe, unsafe, two-process circular-wait, three-process circular-wait, and multi-instance deadlock examples.
•	System Sizing: Configure process and resource-type counts within the supported interface ranges.
•	Matrix Editing: Modify Available, Allocation, Maximum Claim, and Outstanding Request matrices directly in the browser.
•	Need Computation: Compute Need = Maximum − Allocation automatically whenever claims or allocations change.
•	Safety Evaluation: Execute Banker's safety algorithm and display a valid safe sequence or the processes that remain unfinished.
•	Deadlock Detection: Run multi-instance deadlock detection against the outstanding-request matrix.
•	Request Validation: Submit resource requests with remaining-claim, availability, and post-grant safety checks.
•	Graph Visualization: Inspect allocations and pending requests in an interactive SVG resource-allocation graph.
•	Recovery Actions: Resolve deadlocks via process termination, rollback-style resource release, resource preemption, or automatic recovery.
•	Trace and Automated Tests: Review live execution logs and run built-in validation tests to verify core behaviour.
•	Responsive Layout: Work comfortably across desktop viewports and smaller screens.
4. Technology Used
Programming Languages
•	HTML5 — Structures the dashboard layout, forms, matrix tables, status banners, and interactive panels.
•	CSS3 — Handles responsive grids, visual hierarchy, cards, gradients, transitions, and polished styling.
•	Vanilla JavaScript (ES6+) — Drives state management, matrix validation, Banker's safety and detection algorithms, request simulation, recovery actions, SVG graph rendering, and built-in tests.
Libraries and Tools
•	Zero External Runtime Frameworks — No third-party JavaScript framework or external runtime library is needed.
•	Native Browser DOM APIs — Used for reading user inputs, updating tables, and refreshing dashboard metrics and logs.
•	Inline SVG — Renders the live resource-allocation graph directly inside the browser.
Other Tools
•	Code Editor: Visual Studio Code or any standard text editor for editing the source file.
•	Web Browser: Google Chrome or Microsoft Edge for running and testing the simulation.
•	Version Control: Git and GitHub are recommended for tracking revisions once repository details are added.
Because the application is delivered as a self-contained client-side HTML file, it requires no backend server, database, build step, package installation, or external API.
5. Flow Diagram
The diagram below outlines the end-to-end operational flow of the toolkit from initial setup through analysis, recovery, and display updates:
START	Open the toolkit in a modern web browser.
1. System Setup	Load a preset scenario OR configure a custom process and resource count.
2. Matrix Input & Editing	Enter or edit Available, Allocation, Maximum, and Request values.
3. Input Validation	Verify matrix dimensions, non-negative integers, and claim bounds.
4. Select Operation	Branch into one of four core workflows:
   ├─ Banker's Safety	Calculate Need → Search for safe sequence → Report SAFE or UNSAFE.
   ├─ Deadlock Detection	Evaluate Request against Work → Release finishable allocations → Report unfinished processes.
   ├─ Resource Request	Check Need and Available → Tentatively grant → Run safety check → Commit or roll back.
   └─ Recovery Centre	Terminate, roll back, preempt, or auto-recover → Re-run deadlock detection.
5. Refresh View	Update summary statistics, the SVG resource-allocation graph, and the execution trace.
END / Continue	Continue experimenting with new edits or scenarios, or conclude the session.
6. Revision Tracking on GitHub
Repository Name	[Enter your GitHub repository name]
GitHub Link	[Paste your GitHub repository URL]
Version / Branch	[e.g., v1.0 / main]
Suggested revision history — replace these sample entries with real commits once the repository is published:
•	Initial commit — add the first toolkit prototype.
•	Algorithm update — implement Banker's safety and deadlock detection.
•	Recovery update — add termination, rollback-style release and preemption.
•	UI update — modernize dashboard, responsive layout and graph.
•	Documentation update — add report, usage notes and test evidence.
Please do not list these sample commit messages as actual repository history unless matching commits exist in your GitHub repository.
7. Conclusion and Future Scope
This project offers a hands-on workspace for studying core operating-system deadlock concepts. By bringing resource matrices, Banker's safety checking, deadlock detection, request validation, graph visualization, and recovery actions together in one browser application, it makes abstract scheduling and allocation trade-offs easier to test and see.
Future Scope
•	JSON Import/Export: Save, import, and export custom simulation scenarios as JSON files.
•	Step-by-Step Animation: Add step-by-step algorithm animation and a timeline of state transitions.
•	Undo/Redo and Snapshots: Support undo/redo controls and before-and-after recovery snapshots.
•	Configurable Victim Policies: Add configurable victim-selection criteria such as process priority, runtime, and rollback cost.
•	Expanded Test Suite: Broaden automated test coverage with boundary cases and downloadable test reports.
•	Backend Persistence: Introduce a backend service and database for shared or multi-user scenarios.
•	Resource-Ordering Exercise: Add an interactive exercise focused on global resource ordering to prevent circular wait.
•	Accessibility: Enhance keyboard navigation, focus handling, and screen-reader support.
8. References
1.	Silberschatz, A., Galvin, P. B., and Gagne, G. Operating System Concepts. Wiley. Topics: deadlocks, resource allocation, avoidance, detection and recovery.
2.	Tanenbaum, A. S., and Bos, H. Modern Operating Systems. Pearson. Topics: processes, resource management and deadlocks.
3.	MDN Web Docs — HTML: https://developer.mozilla.org/en-US/docs/Web/HTML
4.	MDN Web Docs — CSS: https://developer.mozilla.org/en-US/docs/Web/CSS
5.	MDN Web Docs — JavaScript: https://developer.mozilla.org/en-US/docs/Web/JavaScript
6.	WHATWG — HTML Living Standard: https://html.spec.whatwg.org/
 
Appendix A. Project Elaboration and Deadlock Lifecycle
Static textbook examples can make deadlock mechanics feel abstract until students trace how resource claims, allocations, and wait edges interact over time. This simulation turns those concepts into an interactive model. In operating systems, a deadlock occurs when a set of processes becomes permanently blocked because each process holds one or more resources while waiting for another resource held by another process in the same set.
 
Figure A.1: Circular-wait resource allocation cycle, the four Coffman necessary conditions, and the five-stage avoidance, detection, and recovery workflow.
A.1 Inputs and Data Model
The simulated system models n processes and m resource types. Available records free units per resource type; Allocation records units currently assigned to each process; Maximum records each process's declared peak claim; and Need is computed as Maximum − Allocation. Request captures outstanding units each process is waiting on for deadlock detection, while an active flag tracks whether a process is still running or has terminated.
A.2 Banker's Safety Algorithm
The safety check starts with Work equal to Available and marks inactive processes as already finished. It repeatedly searches for an unfinished process whose Need is less than or equal to Work across every resource type, treats that process as able to finish, adds its Allocation back into Work, and records it in the safe sequence. If every active process finishes, the state is safe and has at least one valid completion order; otherwise it is unsafe. An unsafe state means guaranteed completion cannot be assured under current maximum claims—it is not automatically a deadlock yet.
A.3 Deadlock Detection
Deadlock detection initializes Work to Available. Inactive processes and active processes with zero outstanding requests are initially marked finishable. The algorithm then repeatedly finds an active process whose Request vector is less than or equal to Work, returns its Allocation to Work, and marks it finished. Once no further progress is possible, any remaining unfinished active process is reported as deadlocked based on the active request matrix.
A.4 Request and Recovery Simulation
When a process submits a request, the toolkit verifies that the process is active, the requested unit count is a positive integer, and the request does not exceed remaining Need. If the requested units exceed what is currently Available, the request is recorded as an outstanding wait. Otherwise, Available and Allocation are tentatively updated and Banker's safety check runs: the state is kept only if it stays safe, and rolled back if granting the units would create an unsafe state.
When a deadlock is detected, recovery options include terminating a victim process and releasing its resources, rolling a process back to release its current allocation and clear its pending request while keeping it active, or preempting selected resource units. Automatic recovery repeatedly picks the deadlocked process holding the fewest total units as a straightforward heuristic. In real operating systems, recovery requires careful attention to checkpoints, preemptibility, data consistency, and starvation.
A.5 Visualization, Interface and Testing
The resource-allocation graph draws processes as circles and resource types as rounded rectangles with instance markers. Solid arrows from resources to processes represent current allocations, dashed arrows from processes to resources represent pending requests, and red highlights flag deadlocked processes. Summary cards report active processes, utilization, allocated and free units, deadlocked counts, and the latest safe sequence, while the execution log and built-in test runner verify key scenarios.
A.6 Limitations
•	Volatile Browser State: Simulation state resides in browser memory and resets when the page is refreshed.
•	No Kernel Integration: The toolkit does not inspect real OS processes, kernel locks, or hardware devices.
•	Simulated Recovery: Termination, rollback, and preemption model conceptual behaviour rather than real OS or device actions.
•	Simple Victim Heuristic: Automatic recovery selects the minimum-allocation process rather than optimizing for cost or priority.
•	Simplified Multi-Instance Graph: The SVG view offers a compact resource-type graph rather than an expanded instance-level wait graph.
Appendix B. Problem Statement
Design and build an interactive toolkit that helps explore deadlock prevention, avoidance, detection, and recovery in real time. The application should implement Banker's algorithm, render resource-allocation graphs for clarity, and allow users to test custom scenarios and deadlock cases.
Implementation Scope: The delivered application runs directly in the browser for immediate interactive experimentation. It demonstrates avoidance, detection, and recovery alongside the four Coffman conditions, without attempting live monitoring of an underlying host operating system.
 
Appendix C. Solution / Complete Project Code
Below is the complete standalone source code for the Deadlock Prevention and Recovery Toolkit, combining HTML5 structure, CSS3 styling, and ES6+ JavaScript simulation logic in a single file.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Deadlock Toolkit — Prevention & Recovery</title>
<style>
:root{
  --bg:#0b1020;--panel:#121a2b;--panel2:#1a2539;--border:#293650;
  --txt:#edf3ff;--muted:#9aabc5;--dim:#71829e;
  --ok:#39d6a0;--warn:#f2bd55;--bad:#ff6b72;--accent:#72a7ff;--purple:#b99aff;
  --mono:ui-monospace,SFMono-Regular,Consolas,monospace;
}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(circle at 10% 0%,#172541 0,transparent 32%),var(--bg);color:var(--txt);font:14px/1.55 Inter,Segoe UI,Arial,sans-serif;padding:24px;max-width:1500px;margin:auto}
h1{font-size:25px;line-height:1.2;margin:0;font-weight:750;letter-spacing:-.5px}
h2{font-size:15px;margin:0 0 12px;font-weight:700}
h3{font-size:13px;margin:0 0 8px;color:#dce7fb}
p{margin:6px 0;color:var(--muted)}
.sub{color:var(--muted);font-size:13px;margin-top:6px}
.top{display:flex;justify-content:space-between;gap:16px;align-items:flex-start;flex-wrap:wrap}
.eyebrow{font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--accent);font-weight:800;margin-bottom:8px}
.pill{border:1px solid var(--border);background:#17243a;border-radius:999px;padding:5px 10px;color:var(--muted);font-size:11px}
.card{background:linear-gradient(160deg,rgba(24,36,57,.98),rgba(17,26,43,.98));border:1px solid var(--border);border-radius:14px;padding:16px;box-shadow:0 8px 28px #0002}
.grid{display:grid;gap:14px}.stats{grid-template-columns:repeat(auto-fit,minmax(145px,1fr));margin:18px 0}
.cols{grid-template-columns:minmax(340px,1.08fr) minmax(320px,.92fr)}
.stat .k{font-size:10px;color:var(--dim);text-transform:uppercase;letter-spacing:1px;font-weight:700}
.stat .v{font-size:25px;font-weight:750;margin-top:3px;font-variant-numeric:tabular-nums}
.stat .d{font-size:11px;color:var(--muted);margin-top:2px}
.banner{border-radius:10px;padding:10px 13px;margin:15px 0;font-size:13px;border:1px solid var(--border);background:#18243a;color:var(--muted)}
.banner.ok{border-color:#236e58;background:#10352f;color:#8bf0ca}.banner.warn{border-color:#80602b;background:#382b16;color:#ffdc8c}.banner.bad{border-color:#843d48;background:#3c2029;color:#ffabb0}
.row{display:flex;align-items:center;gap:8px;flex-wrap:wrap}.spread{justify-content:space-between}
button,select,input{font:inherit}
button{cursor:pointer}
.btn,select,input[type=number],input[type=text]{background:var(--panel2);border:1px solid var(--border);color:var(--txt);border-radius:8px;padding:7px 10px;font-size:12px}
.btn{transition:.15s}.btn:hover{filter:brightness(1.18);transform:translateY(-1px)}
.btn.primary{background:#dce9ff;color:#10203b;border-color:#dce9ff;font-weight:750}
.btn.danger{border-color:#9c4853;color:#ff9ba2}.btn.warnb{border-color:#896b35;color:#ffda8c}.btn.good{border-color:#26765e;color:#80edc5}
.btn:disabled{opacity:.4;cursor:not-allowed;transform:none}
select{max-width:100%}input[type=number]{width:58px;text-align:center;font-variant-numeric:tabular-nums}
table{border-collapse:collapse;width:auto;max-width:100%;margin:4px 0 13px}
th,td{padding:5px 7px;text-align:center;font-size:12px;color:var(--muted);border-bottom:1px solid #26334a}
th{color:#c8d7ef;font-weight:700}
td input{width:54px!important;padding:5px!important}
.mut{font-size:11px;color:var(--dim)}.hint{font-size:11px;color:var(--dim);margin-top:8px}
.chip{display:inline-block;border:1px solid var(--border);background:#1b2940;border-radius:7px;padding:3px 8px;margin:2px;font-size:12px}
.chip.bad{border-color:#8d414d;color:#ff9ba2;background:#351e29}.chip.ok{border-color:#26765e;color:#8bf0ca}
.log{font:11px/1.8 var(--mono);color:#b6c6df;max-height:280px;overflow:auto;white-space:normal}
.log .ok{color:var(--ok)}.log .bad{color:var(--bad)}.log .warn{color:var(--warn)}
.bar{height:6px;border-radius:5px;background:#26344d;overflow:hidden;margin-top:7px}.bar i{display:block;height:100%;background:linear-gradient(90deg,#6b9cff,#48d8ad);width:0;transition:width .25s}
hr{border:0;border-top:1px solid var(--border);margin:14px 0}
.section{margin-top:14px}.matrix-wrap{overflow-x:auto}
.kv{display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:8px}
.note{background:#101b2d;border:1px solid #263650;border-radius:9px;padding:10px;font-size:12px;color:var(--muted)}
.note strong{color:#e7f0ff}.two{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.condition{padding:10px;border:1px solid var(--border);border-radius:9px;background:#111c2e}
.condition b{display:block;font-size:12px;color:#dce8fa}.condition span{font-size:11px;color:var(--muted)}
svg{display:block;width:100%;height:auto;min-height:260px}
.tabs{display:flex;gap:7px;flex-wrap:wrap;margin:12px 0}
.tab{padding:7px 11px;border-radius:8px;border:1px solid var(--border);background:#142139;color:var(--muted);font-size:12px;cursor:pointer}
.tab.active{background:#dce9ff;color:#10203b;border-color:#dce9ff;font-weight:700}
.hidden{display:none!important}
@media(max-width:900px){body{padding:14px}.cols{grid-template-columns:1fr}}
@media(max-width:520px){.two{grid-template-columns:1fr}h1{font-size:21px}}
</style>
 
<style id="modern-visual-upgrade">
:root{
 --bg:#070b18;--panel:#10182b;--panel2:#17233b;--border:rgba(139,164,210,.18);
 --txt:#f4f7ff;--muted:#a8b6d2;--dim:#8292b2;
 --ok:#43e6b0;--warn:#ffc66d;--bad:#ff718b;--accent:#7cafff;--purple:#c4a4ff;
}
html{scroll-behavior:smooth}
body{
 max-width:1600px;padding:30px 34px 54px;
 background:
  radial-gradient(ellipse at 8% -10%,rgba(69,111,255,.23),transparent 34%),
  radial-gradient(ellipse at 92% 2%,rgba(171,91,255,.16),transparent 30%),
  radial-gradient(ellipse at 50% 100%,rgba(33,205,184,.08),transparent 35%),#070b18;
}
body:before{
 content:"";position:fixed;inset:0;pointer-events:none;z-index:-1;opacity:.19;
 background-image:linear-gradient(rgba(130,158,210,.08) 1px,transparent 1px),linear-gradient(90deg,rgba(130,158,210,.08) 1px,transparent 1px);
 background-size:42px 42px;mask-image:linear-gradient(to bottom,black,transparent 85%);
}
.top{padding:10px 2px 22px;align-items:center}
.eyebrow{display:flex;align-items:center;gap:9px;color:#8ebaff;letter-spacing:2px}
.eyebrow:before{content:"";width:23px;height:2px;border-radius:2px;background:linear-gradient(90deg,#68a7ff,#bd91ff)}
h1{font-size:clamp(27px,3vw,39px);letter-spacing:-1.1px;background:linear-gradient(100deg,#fff 8%,#b8d1ff 55%,#c4a5ff);-webkit-background-clip:text;background-clip:text;color:transparent}
.sub{max-width:850px;font-size:13px;line-height:1.7}
.pill{background:rgba(31,48,78,.55);border-color:rgba(140,170,220,.22);color:#b8c8e5;backdrop-filter:blur(12px);letter-spacing:.6px}
.card{
 background:linear-gradient(145deg,rgba(20,31,54,.91),rgba(12,20,37,.94));
 border:1px solid rgba(143,169,218,.17);border-radius:18px;
 box-shadow:0 16px 42px rgba(0,0,0,.22),inset 0 1px 0 rgba(255,255,255,.035);
 backdrop-filter:blur(16px);transition:border-color .2s,transform .2s,box-shadow .2s;
}
.card:hover{border-color:rgba(126,168,255,.32);box-shadow:0 18px 48px rgba(0,0,0,.28),inset 0 1px 0 rgba(255,255,255,.05)}
.stats .card{position:relative;overflow:hidden;min-height:116px}
.stats .card:after{content:"";position:absolute;width:90px;height:90px;border-radius:50%;right:-38px;top:-42px;background:rgba(112,157,255,.09);filter:blur(2px)}
.stat .k{letter-spacing:1.25px;color:#94a8ca}
.stat .v{font-size:29px;letter-spacing:-.7px}
.stat:nth-child(1) .v{color:#9ec4ff}.stat:nth-child(2) .v{color:#c1a5ff}
.stat:nth-child(3) .v{color:#61e1c0}.stat:nth-child(4) .v{color:#f6cb80}
.stat:nth-child(5) .v{color:#ff91a2}.stat:nth-child(6) .v{color:#a9c8ff}
.banner{border-radius:12px;padding:13px 16px;background:rgba(24,39,66,.78);border-color:rgba(137,167,220,.2);box-shadow:0 8px 24px #0002}
.banner.ok{background:rgba(14,74,59,.43);border-color:rgba(67,230,176,.38);color:#a1f5d7}
.banner.warn{background:rgba(93,64,20,.38);border-color:rgba(255,198,109,.38);color:#ffdfa2}
.banner.bad{background:rgba(91,30,48,.4);border-color:rgba(255,113,139,.4);color:#ffb4c1}
.btn,select,input[type=number],input[type=text]{
 border-radius:10px;background:rgba(31,46,74,.8);border-color:rgba(139,165,210,.23);padding:9px 12px;
 transition:all .18s ease
}
.btn{font-weight:650;letter-spacing:.1px}
.btn:hover{border-color:rgba(136,178,255,.65);box-shadow:0 6px 18px rgba(61,111,210,.16)}
.btn.primary{background:linear-gradient(110deg,#8fc4ff,#c1a8ff);border:0;color:#101a31;box-shadow:0 6px 20px rgba(113,157,255,.22)}
.btn.primary:hover{filter:brightness(1.08);box-shadow:0 8px 25px rgba(113,157,255,.32)}
.btn.good{background:rgba(32,117,91,.22);border-color:rgba(67,230,176,.4);color:#91f0cd}
.btn.danger{background:rgba(132,47,65,.2);border-color:rgba(255,113,139,.42);color:#ffabb9}
.btn.warnb{background:rgba(126,89,30,.2);border-color:rgba(255,198,109,.42);color:#ffdc9c}
select:focus,input:focus{outline:2px solid rgba(124,175,255,.42);outline-offset:1px}
table{border-collapse:separate;border-spacing:0 4px}
th{color:#9eb3d8;text-transform:uppercase;font-size:10px;letter-spacing:.8px}
td,th{border-bottom:0}
tbody tr{background:rgba(34,49,77,.32)}
tbody td:first-child,tbody th:first-child{border-radius:8px 0 0 8px}
tbody td:last-child{border-radius:0 8px 8px 0}
td input{background:rgba(8,15,29,.75)!important;border-color:rgba(139,165,210,.19)!important}
.mut{color:#91a4c8}
.hint{color:#8295b8;line-height:1.6}
.chip{background:rgba(35,54,87,.6);border-color:rgba(135,164,215,.2);border-radius:8px}
.note,.condition{background:rgba(13,23,42,.7);border-color:rgba(132,160,210,.18);border-radius:12px}
.condition{padding:13px;transition:transform .18s,border-color .18s}
.condition:hover{transform:translateY(-2px);border-color:rgba(135,173,255,.38)}
.condition b{color:#dce8ff;margin-bottom:4px}
.log{font-size:11px;line-height:1.9;padding:5px 2px}
.log>div{padding:2px 0;border-bottom:1px solid rgba(130,153,195,.08)}
hr{border-color:rgba(139,165,210,.15)}
.bar{height:7px;background:rgba(112,136,180,.18)}
.bar i{background:linear-gradient(90deg,#6ba9ff,#a58cff,#47e1b4);box-shadow:0 0 12px rgba(99,175,255,.35)}
.tabs{padding:3px}
.tab{border-radius:10px;background:rgba(26,42,69,.72);border-color:rgba(140,165,210,.18)}
.tab.active{background:linear-gradient(110deg,#9ccaff,#c3aaff);color:#101a31}
.section{margin-top:16px}
svg{filter:drop-shadow(0 8px 14px rgba(0,0,0,.16))}
#rag{border-radius:13px;background:radial-gradient(ellipse at 50% 50%,rgba(67,100,160,.11),transparent 70%)}
#loadPreset{border-color:rgba(125,174,255,.3)}
@keyframes softPulse{0%,100%{box-shadow:0 0 0 0 rgba(67,230,176,0)}50%{box-shadow:0 0 0 5px rgba(67,230,176,.05)}}
.banner.ok{animation:softPulse 2.8s ease-in-out 1}
@media(max-width:900px){body{padding:18px 14px 38px}.top{padding-top:2px}}
@media(max-width:520px){.card{padding:13px;border-radius:14px}.stats .card{min-height:102px}.stat .v{font-size:24px}}
</style>
 
</head>
<body>
<header class="top">
  <div><div class="eyebrow">OPERATING SYSTEMS · INTERACTIVE LAB</div><h1>Deadlock Prevention &amp; Recovery Toolkit</h1>
  <div class="sub">Banker's safety algorithm · multi-instance deadlock detection · resource-allocation graph · prevention strategies · recovery simulation</div></div>
  <div class="row"><span class="pill">LOCAL SIMULATION</span><span class="pill">NO BACKEND REQUIRED</span></div>
</header>
<div class="banner" id="status" role="status">Load a scenario or create your own system, then run an algorithm.</div>
 
<div class="grid stats">
  <div class="card stat"><div class="k">System state</div><div class="v" id="st-state">Unknown</div><div class="d" id="st-stated">Run a check</div></div>
  <div class="card stat"><div class="k">Active processes</div><div class="v" id="st-proc">0</div><div class="d" id="st-procd">0 resource types</div></div>
  <div class="card stat"><div class="k">Resource utilization</div><div class="v" id="st-util">0%</div><div class="bar"><i id="st-utilbar"></i></div></div>
  <div class="card stat"><div class="k">Allocated units</div><div class="v" id="st-alloc">0</div><div class="d" id="st-free">Free: 0</div></div>
  <div class="card stat"><div class="k">Deadlocked processes</div><div class="v" id="st-dead">0</div><div class="d" id="st-deadd">None detected</div></div>
  <div class="card stat"><div class="k">Safe sequence</div><div class="v" id="st-seq" style="font-size:14px">—</div><div class="d" id="st-seqd">Banker's check</div></div>
</div>
 
<div class="card">
  <div class="row spread">
    <div class="row">
      <select id="preset" aria-label="Scenario">
        <option value="safe">Classic safe state (5 processes · 3 resources)</option>
        <option value="unsafe">Unsafe state (5 processes · 3 resources)</option>
        <option value="dl2">Deadlock: P0 ↔ P1 (2 · 2)</option>
        <option value="dl3">Circular wait (3 · 3)</option>
        <option value="dlm">Multi-instance deadlock (3 · 3)</option>
      </select>
      <button class="btn" id="loadPreset">Load scenario</button>
      <button class="btn" id="clearAll">Clear all</button>
    </div>
    <div class="row"><span class="mut">Custom system:</span>
      <label class="mut" for="cfg-n">Processes</label><select id="cfg-n"></select>
      <label class="mut" for="cfg-m">Resources</label><select id="cfg-m"></select>
      <button class="btn" id="resize">Apply size</button>
    </div>
  </div>
  <div class="hint">Edit the matrix values, then run the relevant check. Resource totals are calculated as Available + all allocated instances.</div>
</div>
 
<div class="grid cols section">
  <div class="grid">
    <section class="card">
      <div class="row spread"><h2>System resource matrices</h2><span class="pill">Editable inputs</span></div>
      <div class="mut">Available — currently free units per resource type</div><div class="matrix-wrap"><table id="t-avail"></table></div>
      <div class="mut">Allocation — units currently held by each process</div><div class="matrix-wrap"><table id="t-alloc"></table></div>
      <div class="mut">Maximum claim — maximum units each process may need</div><div class="matrix-wrap"><table id="t-max"></table></div>
      <div class="mut">Outstanding request — units each process is currently waiting for (detection)</div><div class="matrix-wrap"><table id="t-req"></table></div>
      <div class="note" id="needline">Need = Maximum − Allocation</div>
      <div class="row section"><button class="btn primary" id="runSafety">Run Banker's safety check</button><button class="btn" id="runDetect">Detect deadlock</button></div>
    </section>
 
    <section class="card">
      <h2>Resource request simulator</h2>
      <p>Submit a new request. The toolkit checks the process's remaining claim, available units and the resulting safe state before granting it.</p>
      <div class="row section">
        <label class="mut" for="rq-p">Process</label><select id="rq-p"></select>
        <label class="mut" for="rq-r">Resource</label><select id="rq-r"></select>
        <label class="mut" for="rq-a">Units</label><input type="number" id="rq-a" min="1" value="1">
        <button class="btn primary" id="submitRequest">Submit request</button>
      </div>
      <div class="hint">A request that exceeds Need is rejected. A request exceeding Available is queued as an outstanding wait. An unsafe tentative allocation is rolled back.</div>
    </section>
 
    <section class="card">
      <h2>Recovery center</h2>
      <div id="recoverUI" class="mut">Run deadlock detection to see available recovery actions.</div>
    </section>
  </div>
 
  <div class="grid">
    <section class="card">
      <div class="row spread"><h2>Resource allocation graph</h2><span class="pill">Live graph</span></div>
      <svg id="rag" viewBox="0 0 520 360" role="img" aria-label="Resource allocation graph"></svg>
      <div class="hint">Square = resource type · circle = process · solid arrow R → P = allocated · dashed arrow P → R = request · red = deadlocked process. Instance dots show allocated/free units.</div>
    </section>
    <section class="card">
      <div class="row spread"><h2>Execution trace</h2><button class="btn" id="clearLog">Clear trace</button></div>
      <div class="log" id="log">— Ready. Load a preset or edit the matrices. —</div>
    </section>
  </div>
</div>
 
<section class="card section">
  <h2>Deadlock prevention — four necessary conditions</h2>
  <p>Deadlock requires all four conditions to hold simultaneously. A prevention strategy breaks at least one condition.</p>
  <div class="two section">
    <div class="condition"><b>1. Mutual Exclusion</b><span>Some resources are non-shareable. Prevention example: make resources shareable where the resource type safely permits it.</span></div>
    <div class="condition"><b>2. Hold and Wait</b><span>A process holds resources while waiting for more. Prevention example: require a process to request all required resources before it starts.</span></div>
    <div class="condition"><b>3. No Preemption</b><span>Resources cannot normally be forcibly taken. Prevention example: allow safe preemption or release held resources when a request cannot be met.</span></div>
    <div class="condition"><b>4. Circular Wait</b><span>Processes form a circular chain of waiting. Prevention example: impose a global resource ordering and request resources only in increasing order.</span></div>
  </div>
  <div class="note section"><strong>Important distinction:</strong> Banker's algorithm is an avoidance algorithm: it grants a request only when the resulting state remains safe. It is not the same as breaking one of the four deadlock conditions.</div>
</section>
 
<section class="card section">
  <div class="row spread"><h2>Built-in validation lab</h2><button class="btn good" id="runTests">Run automated tests</button></div>
  <p>Run the built-in checks to verify the safe-state algorithm, unsafe-state handling, deadlock detection and recovery behaviour.</p>
  <div id="testResults" class="log">No tests run yet.</div>
</section>
 
<script>
"use strict";
const $ = id => document.getElementById(id);
const clone = x => JSON.parse(JSON.stringify(x));
const sum = a => a.reduce((x,y)=>x+y,0);
const zeros = (n,m) => Array.from({length:n},()=>Array(m).fill(0));
const range = n => Array.from({length:n},(_,i)=>i);
const vector = a => a.join(", ");
const PRESETS = {
 safe:{n:5,m:3,avail:[3,3,2],alloc:[[0,1,0],[2,0,0],[3,0,2],[2,1,1],[0,0,2]],max:[[7,5,3],[3,2,2],[9,0,2],[2,2,2],[4,3,3]],req:[[0,0,0],[0,0,0],[0,0,0],[0,0,0],[0,0,0]]},
 unsafe:{n:5,m:3,avail:[0,1,0],alloc:[[0,1,0],[2,0,0],[3,0,2],[2,1,1],[0,0,2]],max:[[7,5,3],[3,2,2],[9,0,2],[2,2,2],[4,3,3]],req:[[0,0,0],[0,0,0],[0,0,0],[0,0,0],[0,0,0]]},
 dl2:{n:2,m:2,avail:[0,0],alloc:[[1,0],[0,1]],max:[[1,1],[1,1]],req:[[0,1],[1,0]]},
 dl3:{n:3,m:3,avail:[0,0,0],alloc:[[1,0,0],[0,1,0],[0,0,1]],max:[[1,1,0],[0,1,1],[1,0,1]],req:[[0,1,0],[0,0,1],[1,0,0]]},
 dlm:{n:3,m:3,avail:[0,0,0],alloc:[[2,0,0],[0,1,0],[0,0,1]],max:[[3,1,0],[0,1,1],[2,0,1]],req:[[0,1,0],[0,0,1],[2,0,0]]}
};
let N=5,M=3;
let state={avail:[],alloc:[],max:[],req:[],active:[]};
let dead=[],lastSeq=null,lastCheck="none",snapshots=[];
let syncing=false;
 
function fresh(n,m){
 return {avail:Array(m).fill(0),alloc:zeros(n,m),max:zeros(n,m),req:zeros(n,m),active:Array(n).fill(true)};
}
function setState(s){N=s.alloc.length;M=s.avail.length;state=clone(s);dead=[];lastSeq=null;lastCheck="none";snapshots=[];renderAll();}
function log(msg,cls=""){const el=$("log");if(el.textContent.startsWith("— Ready"))el.innerHTML="";const d=document.createElement("div");if(cls)d.className=cls;d.textContent=msg;el.appendChild(d);el.scrollTop=el.scrollHeight;while(el.children.length>100)el.removeChild(el.firstChild);}
function banner(type,msg){$("status").className="banner "+type;$("status").textContent=msg;}
function active(i){return state.active[i]!==false;}
function validState(){
 if(state.avail.length!==M||state.alloc.length!==N||state.max.length!==N||state.req.length!==N)return "Matrix dimensions do not match.";
 for(let j=0;j<M;j++)if(!Number.isInteger(state.avail[j])||state.avail[j]<0)return "Available values must be non-negative integers.";
 for(let i=0;i<N;i++)for(let j=0;j<M;j++){
  for(const k of ["alloc","max","req"])if(!Number.isInteger(state[k][i][j])||state[k][i][j]<0)return "Matrix values must be non-negative integers.";
  if(active(i)&&state.max[i][j]<state.alloc[i][j])return `Invalid state: Allocation exceeds Maximum for P${i}, R${j}.`;
 }
 return "";
}
function needMatrix(){return state.max.map((r,i)=>r.map((v,j)=>Math.max(0,v-state.alloc[i][j])));}
function safetyTrace(){
 const err=validState();if(err)return {error:err,safe:false,seq:[],trace:[]};
 const need=needMatrix(),work=state.avail.slice(),finish=state.active.map(v=>!v),seq=[],trace=[];
 let changed=true;
 while(changed){
  changed=false;
  for(let i=0;i<N;i++){
   if(!finish[i]&&need[i].every((v,j)=>v<=work[j])){
    const before=work.slice();for(let j=0;j<M;j++)work[j]+=state.alloc[i][j];
    finish[i]=true;seq.push(i);trace.push({i,need:need[i].slice(),before,after:work.slice()});changed=true;
   }
  }
 }
 return {safe:finish.every(Boolean),seq,trace,stuck:range(N).filter(i=>!finish[i]),need,work};
}
function detectDeadlock(){
 const err=validState();if(err)return {error:err,dead:[]};
 const work=state.avail.slice();
 // A process with no outstanding request can finish; inactive processes are ignored.
 const finish=state.active.map((v,i)=>!v||state.req[i].every(x=>x===0));
 let changed=true;
 while(changed){
  changed=false;
  for(let i=0;i<N;i++)if(!finish[i]&&state.req[i].every((v,j)=>v<=work[j])){
   for(let j=0;j<M;j++)work[j]+=state.alloc[i][j];
   finish[i]=true;changed=true;
  }
 }
 return {dead:range(N).filter(i=>!finish[i]),work};
}
function totals(){
 const total=state.avail.map((v,j)=>v+state.alloc.reduce((t,row,i)=>t+(active(i)?row[j]:0),0));
 const allocated=total.map((v,j)=>v-state.avail[j]);
 return {total,allocated,free:state.avail.slice(),all:sum(total),held:sum(allocated)};
}
function syncFromInputs(){
 if(syncing)return;
 const read=(id,rows,cols)=>Array.from({length:rows},(_,i)=>Array.from({length:cols},(_,j)=>{
  const el=document.querySelector(`#${id} input[data-i="${i}"][data-j="${j}"]`);
  return el?Math.max(0,Math.floor(Number(el.value)||0)):0;
 }));
 const av=read("t-avail",1,M)[0];
 if(av.length===M)state.avail=av;
 state.alloc=read("t-alloc",N,M);state.max=read("t-max",N,M);state.req=read("t-req",N,M);
}
function tableHTML(id,key,rows,cols,oneRow=false){
 let html="<thead><tr>"+(oneRow?"":"<th>Process</th>")+range(cols).map(j=>`<th>R${j}</th>`).join("")+"</tr></thead><tbody>";
 for(let i=0;i<rows;i++){
  html+="<tr>"+(oneRow?"":`<th>P${i}${active(i)?"":" (ended)"}</th>`)+range(cols).map(j=>`<td><input type="number" min="0" step="1" data-i="${i}" data-j="${j}" aria-label="${key} ${i} ${j}" value="${oneRow?state[key][j]:state[key][i][j]}" ${!oneRow&&!active(i)?"disabled":""}></td>`).join("")+"</tr>";
 }
 return html+"</tbody>";
}
function buildTables(){
 syncing=true;
 $("t-avail").innerHTML=tableHTML("t-avail","avail",1,M,true);
 $("t-alloc").innerHTML=tableHTML("t-alloc","alloc",N,M);
 $("t-max").innerHTML=tableHTML("t-max","max",N,M);
 $("t-req").innerHTML=tableHTML("t-req","req",N,M);
 $("rq-p").innerHTML=range(N).filter(active).map(i=>`<option value="${i}">P${i}</option>`).join("");
 $("rq-r").innerHTML=range(M).map(j=>`<option value="${j}">R${j}</option>`).join("");
 const need=needMatrix();
 $("needline").textContent="Need = Maximum − Allocation: "+need.map((r,i)=>`P${i} [${vector(r)}]${active(i)?"":" (inactive)"}`).join("  |  ");
 syncing=false;
}
function renderStats(){
 const t=totals(),activeN=state.active.filter(Boolean).length;
 $("st-proc").textContent=activeN;$("st-procd").textContent=`${M} resource types`;
 const pct=t.all?Math.round(t.held/t.all*100):0;
 $("st-util").textContent=pct+"%";$("st-utilbar").style.width=pct+"%";
 $("st-alloc").textContent=t.held;$("st-free").textContent=`Free: ${sum(t.free)} of ${t.all}`;
 $("st-dead").textContent=dead.length;$("st-deadd").textContent=dead.length?dead.map(i=>"P"+i).join(", "):"None detected";
 if(dead.length){$("st-state").textContent="Deadlocked";$("st-stated").textContent="Recovery required";}
 else if(lastCheck==="safe"){$("st-state").textContent="Safe";$("st-stated").textContent="Safe sequence exists";}
 else if(lastCheck==="unsafe"){$("st-state").textContent="Unsafe";$("st-stated").textContent="No safe sequence found";}
 else{$("st-state").textContent="Unknown";$("st-stated").textContent="Run a check";}
 $("st-seq").textContent=lastSeq?lastSeq.map(i=>"P"+i).join(" → "):"—";
 $("st-seqd").textContent=lastSeq?"Banker's safe sequence":"Banker's check";
}
function renderGraph(){
 const svg=$("rag"),t=totals();
 const ps=range(N).filter(i=>active(i)&&(sum(state.alloc[i])+sum(state.req[i])+sum(state.max[i])>0));
 const rs=range(M).filter(j=>t.total[j]>0||state.req.some(r=>r[j]>0));
 const py=i=>ps.length===1?180:55+ps.indexOf(i)*245/Math.max(1,ps.length-1);
 const ry=j=>rs.length===1?180:55+rs.indexOf(j)*245/Math.max(1,rs.length-1);
 let out=`<defs>
 <marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0 0 L7 3 L0 6" fill="none" stroke="#a9bad4"/></marker>
 <marker id="arrq" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0 0 L7 3 L0 6" fill="none" stroke="#f2bd55"/></marker>
 <marker id="arrd" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0 0 L7 3 L0 6" fill="none" stroke="#ff6b72"/></marker></defs>`;
 rs.forEach(j=>{
  const y=ry(j),held=t.allocated[j],total=t.total[j];
  out+=`<g><rect x="430" y="${y-22}" width="58" height="44" rx="9" fill="#1a2941" stroke="#577092"/><text x="459" y="${y-4}" text-anchor="middle" font-size="12" font-weight="700">R${j}</text>`;
  for(let k=0;k<Math.min(total,12);k++)out+=`<circle cx="${439+(k%6)*7}" cy="${y+10+Math.floor(k/6)*6}" r="2.5" fill="${k<held?"#72a7ff":"none"}" stroke="#91a7c8"/>`;
  out+=`<text x="459" y="${y+37}" text-anchor="middle" font-size="9" fill="#9aabc5">${state.avail[j]} free</text></g>`;
 });
 ps.forEach(i=>{
  const y=py(i),isDead=dead.includes(i);
  out+=`<g><circle cx="65" cy="${y}" r="19" fill="#1a2941" stroke="${isDead?"#ff6b72":"#577092"}" stroke-width="${isDead?3:1.5}"/><text x="65" y="${y+4}" text-anchor="middle" font-size="12" fill="${isDead?"#ff9ba2":"#edf3ff"}" font-weight="700">P${i}</text></g>`;
 });
 rs.forEach(j=>ps.forEach(i=>{
  const a=state.alloc[i][j],q=state.req[i][j],d=dead.includes(i);
  if(a>0)out+=`<path d="M430 ${ry(j)} C330 ${ry(j)},175 ${py(i)},85 ${py(i)}" fill="none" stroke="${d?"#ff6b72":"#72a7ff"}" stroke-width="1.8" marker-end="url(#${d?"arrd":"arr"})"/><text x="255" y="${(ry(j)+py(i))/2-5}" text-anchor="middle" font-size="10" fill="#c8d7ef">${a}</text>`;
  if(q>0)out+=`<path d="M85 ${py(i)} C175 ${py(i)},330 ${ry(j)},430 ${ry(j)}" fill="none" stroke="${d?"#ff6b72":"#f2bd55"}" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#${d?"arrd":"arrq"})"/><text x="255" y="${(ry(j)+py(i))/2+12}" text-anchor="middle" font-size="10" fill="#ffdc8c">${q}</text>`;
 }));
 if(!ps.length||!rs.length)out+='<text x="260" y="180" text-anchor="middle" font-size="13" fill="#9aabc5">No active allocations or requests to display</text>';
 svg.innerHTML=out;
}
function renderRecovery(){
 const el=$("recoverUI");
 if(!dead.length){el.innerHTML='<span class="mut">No deadlock currently detected. Run detection after entering outstanding requests.</span>';return;}
 const options=dead.map(i=>`<option value="${i}">P${i} (holds ${sum(state.alloc[i])} units)</option>`).join("");
 const resourceOptions=range(M).filter(j=>dead.some(i=>state.alloc[i][j]>0)).map(j=>`<option value="${j}">R${j}</option>`).join("");
 el.innerHTML=`<div class="row"><label class="mut">Victim process</label><select id="rc-p">${options}</select><button class="btn danger" id="killOne">Terminate process</button><button class="btn" id="rollbackOne">Rollback process</button></div>
 <div class="row section"><label class="mut">Resource</label><select id="rc-r">${resourceOptions}</select><label class="mut">Units</label><input id="rc-k" type="number" min="1" value="1"><button class="btn warnb" id="preemptOne">Preempt selected units</button></div>
 <div class="row section"><button class="btn good" id="autoKill">Auto-recover: minimum allocation victim</button></div>
 <div class="hint">Termination ends a process and releases all its resources. Rollback releases its current allocation and clears its outstanding request while keeping it active. Preemption takes only the selected units.</div>`;
 $("killOne").onclick=()=>terminate(Number($("rc-p").value));
 $("rollbackOne").onclick=()=>rollback(Number($("rc-p").value));
 $("preemptOne").onclick=()=>preempt(Number($("rc-p").value),Number($("rc-r").value),Number($("rc-k").value));
 $("autoKill").onclick=()=>autoRecover();
}
function renderAll(){buildTables();renderStats();renderGraph();renderRecovery();}
function runSafety(){
 syncFromInputs();const r=safetyTrace();
 if(r.error){banner("bad",r.error);log(r.error,"bad");return;}
 lastSeq=r.safe?r.seq:null;lastCheck=r.safe?"safe":"unsafe";
 if(r.safe){banner("ok","Safe state. Safe sequence: "+r.seq.map(i=>"P"+i).join(" → "));log("Banker's algorithm: SAFE sequence = "+r.seq.map(i=>"P"+i).join(" → "),"ok");}
 else{banner("warn","Unsafe state. No complete safe sequence exists; unfinished processes: "+r.stuck.map(i=>"P"+i).join(", "));log("Banker's algorithm: UNSAFE; unfinished = "+r.stuck.map(i=>"P"+i).join(", "),"warn");}
 r.trace.forEach(t=>log(`P${t.i}: Need [${vector(t.need)}] ≤ Work [${vector(t.before)}]; process finishes; Work becomes [${vector(t.after)}]`));
 dead=detectDeadlock().dead;renderStats();renderGraph();renderRecovery();
}
function runDetect(){
 syncFromInputs();const r=detectDeadlock();
 if(r.error){banner("bad",r.error);log(r.error,"bad");return;}
 dead=r.dead;
 if(dead.length){banner("bad","Deadlock detected among: "+dead.map(i=>"P"+i).join(", "));log("Detection: deadlocked process set = {"+dead.map(i=>"P"+i).join(", ")+"}","bad");}
 else{banner("ok","No deadlock detected. All active processes can finish under the current request matrix.");log("Detection: no deadlock found","ok");}
 renderStats();renderGraph();renderRecovery();
}
function terminate(i){
 if(!active(i))return;
 const released=state.alloc[i].slice();
 for(let j=0;j<M;j++){state.avail[j]+=state.alloc[i][j];state.alloc[i][j]=0;state.req[i][j]=0;state.max[i][j]=0;}
 state.active[i]=false;log(`Recovery: terminated P${i}; released [${vector(released)}].`,"warn");afterRecovery();
}
function rollback(i){
 if(!active(i))return;
 const released=state.alloc[i].slice();
 for(let j=0;j<M;j++){state.avail[j]+=state.alloc[i][j];state.alloc[i][j]=0;state.req[i][j]=0;}
 log(`Recovery: rolled P${i} back to its initial checkpoint; released [${vector(released)}].`,"warn");afterRecovery();
}
function preempt(i,j,k){
 if(!active(i)||!Number.isFinite(k)||k<=0){banner("warn","Choose an active process and a positive number of units.");return;}
 const take=Math.min(Math.floor(k),state.alloc[i][j]);
 if(take<=0){banner("warn",`P${i} holds no units of R${j}.`);return;}
 state.alloc[i][j]-=take;state.avail[j]+=take;
 log(`Recovery: preempted ${take} unit(s) of R${j} from P${i}.`,"warn");afterRecovery();
}
function afterRecovery(){
 const r=detectDeadlock();dead=r.dead;
 if(!dead.length){banner("ok","Recovery action completed: no deadlock remains.");lastCheck="none";lastSeq=null;log("Recovery result: deadlock resolved.","ok");}
 else{banner("bad","Deadlock remains among: "+dead.map(i=>"P"+i).join(", "));log("Recovery result: remaining deadlocked processes = "+dead.map(i=>"P"+i).join(", "),"bad");}
 renderAll();
}
function autoRecover(){
 let count=0;
 while(dead.length&&count++<N){
  const victim=dead.slice().sort((a,b)=>sum(state.alloc[a])-sum(state.alloc[b]))[0];
  log(`Automatic recovery selected P${victim}, holding ${sum(state.alloc[victim])} unit(s).`,"warn");
  for(let j=0;j<M;j++){state.avail[j]+=state.alloc[victim][j];state.alloc[victim][j]=0;state.req[victim][j]=0;state.max[victim][j]=0;}
  state.active[victim]=false;dead=detectDeadlock().dead;
 }
 afterRecovery();
}
function submitRequest(){
 syncFromInputs();const err=validState();if(err){banner("bad",err);return;}
 const p=Number($("rq-p").value),j=Number($("rq-r").value),a=Math.floor(Number($("rq-a").value));
 if(!active(p)||!Number.isInteger(a)||a<=0){banner("warn","Select an active process and enter a positive whole number of units.");return;}
 const need=state.max[p][j]-state.alloc[p][j];
 log(`Request: P${p} asks for ${a} unit(s) of R${j}; Need=${need}, Available=${state.avail[j]}.`);
 if(a>need){banner("warn","Request rejected: it exceeds this process's remaining maximum claim.");log("Request rejected: request > Need.","warn");return;}
 if(a>state.avail[j]){
  state.req[p][j]+=a;banner("warn",`Request queued: only ${state.avail[j]} unit(s) of R${j} are currently available.`);
  log(`P${p} is now waiting for ${state.req[p][j]} unit(s) of R${j}.`,"warn");dead=detectDeadlock().dead;renderAll();return;
 }
 const backup=clone(state);
 state.avail[j]-=a;state.alloc[p][j]+=a;state.req[p][j]=Math.max(0,state.req[p][j]-a);
 const test=safetyTrace();
 if(test.safe){lastSeq=test.seq;lastCheck="safe";banner("ok","Request granted. The resulting state remains safe.");log("Request granted; post-allocation state is safe.","ok");}
 else{state=backup;banner("warn","Request denied: granting it would create an unsafe state. Changes rolled back.");log("Request denied; tentative allocation rolled back.","warn");}
 dead=detectDeadlock().dead;renderAll();
}
function loadPreset(){
 const p=PRESETS[$("preset").value];setState({...p,active:Array(p.n).fill(true)});
 $("cfg-n").value=N;$("cfg-m").value=M;$("log").innerHTML="— Scenario loaded. Run a check. —";
 banner("info","Scenario loaded. Review the matrices and run Banker's safety check or deadlock detection.");
}
function resizeSystem(){
 syncFromInputs();const n=Number($("cfg-n").value),m=Number($("cfg-m").value),old=clone(state),s=fresh(n,m);
 for(let j=0;j<Math.min(M,m);j++)s.avail[j]=old.avail[j]||0;
 for(let i=0;i<Math.min(N,n);i++){s.active[i]=old.active[i]!==false;for(let j=0;j<Math.min(M,m);j++)for(const k of ["alloc","max","req"])s[k][i][j]=old[k][i][j]||0;}
 setState(s);banner("info",`System resized to ${N} processes × ${M} resource types. Review values before running algorithms.`);
}
function clearAll(){setState(fresh(N,M));$("log").innerHTML="— System cleared. —";banner("info","All matrices cleared. Enter a custom scenario.");}
function init(){
 $("cfg-n").innerHTML=[2,3,4,5,6,7,8].map(n=>`<option value="${n}">${n}</option>`).join("");
 $("cfg-m").innerHTML=[2,3,4,5].map(n=>`<option value="${n}">${n}</option>`).join("");
 $("cfg-n").value=N;$("cfg-m").value=M;
 $("loadPreset").onclick=loadPreset;$("resize").onclick=resizeSystem;$("clearAll").onclick=clearAll;
 $("runSafety").onclick=runSafety;$("runDetect").onclick=runDetect;$("submitRequest").onclick=submitRequest;
 $("clearLog").onclick=()=>$("log").innerHTML="— Trace cleared. —";
 $("runTests").onclick=runTests;
 document.addEventListener("input",e=>{
  if(!e.target.matches("table input"))return;
  syncFromInputs();lastCheck="none";lastSeq=null;dead=detectDeadlock().dead;renderStats();renderGraph();renderRecovery();
  const err=validState();if(err)banner("warn",err);
 });
 loadPreset();
}
function runTests(){
 const results=[];
 const check=(name,fn)=>{try{const ok=fn();results.push({name,ok:!!ok,detail:ok?"Passed":"Unexpected result"});}catch(e){results.push({name,ok:false,detail:e.message});}};
 const original=clone(state),oldN=N,oldM=M;
 check("Classic Banker's example is safe",()=>{setState({...PRESETS.safe,active:Array(5).fill(true)});return safetyTrace().safe;});
 check("Unsafe example has no safe sequence",()=>{setState({...PRESETS.unsafe,active:Array(5).fill(true)});return !safetyTrace().safe;});
 check("Two-process circular wait is detected",()=>{setState({...PRESETS.dl2,active:Array(2).fill(true)});return detectDeadlock().dead.length===2;});
 check("Termination releases held resources",()=>{setState({...PRESETS.dl2,active:Array(2).fill(true)});const before=state.avail[0];terminateForTest(0);return !active(0)&&state.avail[0]===before+1;});
 function terminateForTest(i){for(let j=0;j<M;j++){state.avail[j]+=state.alloc[i][j];state.alloc[i][j]=0;state.req[i][j]=0;state.max[i][j]=0;}state.active[i]=false;}
 setState(original);N=oldN;M=oldM;renderAll();
 $("testResults").innerHTML=results.map(r=>`<div class="${r.ok?"ok":"bad"}">${r.ok?"PASS":"FAIL"} — ${r.name}: ${r.detail}</div>`).join("");
 const passed=results.filter(r=>r.ok).length;
 log(`Automated tests: ${passed}/${results.length} passed.`,passed===results.length?"ok":"warn");
}
init();
</script>
</body>
</html>

