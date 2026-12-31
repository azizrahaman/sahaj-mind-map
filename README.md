# সহজ মাইন্ড ম্যাপ (Sahaj Mind Map)

A very simple, fully offline, single-file mind-mapping tool with a Bengali interface, built for investigation case mapping — connecting people, phone numbers, accounts and money trails layer by layer, where a box in a later layer must link back to an early layer just as easily as to its neighbour.

No installation, no account, no server, no internet. Open `MindMap.html` in any modern browser and start drawing. It was designed to run on ordinary office PCs, including in places where case data must never leave the machine.

## Why it exists

Generic diagram tools are heavy, English-only, and usually cloud-based. This tool was built by a cyber-crime investigation officer in Bangladesh for real case work: tracing how a victim's money moves through mobile-banking accounts, which SIM sits in which handset, and who the onward recipients are — kept in separate, readable layers, with straight orthogonal connector lines that route around other boxes.

## Features

- **Single HTML file** — works completely offline; your data never leaves your computer
- **Bengali interface** throughout, with in-box text editing (double-click a box)
- **Layer-by-layer layout** — arrange by layer or two-sided, boxes centred against what they lead to
- **Easy connections** between any two boxes, whatever layers they sit in
- **Orthogonal or curved lines** with automatic rerouting around boxes, line labels, colours, thickness, dash styles and arrow styles
- **Multi-select** boxes and lines (Ctrl/Shift+click, Shift+drag to rubber-band, Ctrl+A for all) — move, delete, duplicate and restyle together
- **Right-click context menu** on canvas, boxes and lines
- **Frames** to group areas of a map, box lock, align/distribute tools
- **Card design**: colours, text colour, font, shape, status and notes per box
- **Undo/redo** for every operation, autosave in the browser
- **`.mindmap` files** — save, save-as and reopen named case files; older `.json` files and password-protected files from earlier versions also open
- **Export** to PNG and A4 PDF, plus a presentation mode
- Search by name or number, zoom and fit

## How to use

1. Download `MindMap.html` and open it in Chrome or Edge.
2. Click **+** (or right-click the canvas) to add a box; double-click to write inside it.
3. Use the link tool, or right-click a box → যোগাযোগ তৈরি, to connect boxes.
4. **ফাইল সেভ** saves a `.mindmap` file; reopen it later with **ফাইল খুলুন**. The map also autosaves in your browser.
5. Export a PNG/PDF for reports with the export buttons.

## Privacy

Everything runs locally. There is no analytics, no cloud sync and no network call of any kind. Case data stays in your browser storage and in the `.mindmap` files you save.

## বাংলা

সহজ মাইন্ড ম্যাপ একটি সম্পূর্ণ অফলাইন, এক-ফাইলের মাইন্ড-ম্যাপিং টুল। তদন্তের মামলায় ব্যক্তি, মোবাইল নম্বর, অ্যাকাউন্ট ও টাকার লেনদেনের ধাপগুলো লেয়ারে লেয়ারে সাজিয়ে যোগাযোগের লাইন টানার জন্য এটি বানানো। কোনো ইনস্টলেশন বা ইন্টারনেট লাগে না — `MindMap.html` ব্রাউজারে খুললেই চলবে। ডেটা আপনার কম্পিউটারেই থাকে, কোথাও পাঠানো হয় না।

## License

MIT — see [LICENSE](LICENSE).
