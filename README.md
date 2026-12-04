--[[ ==========================================================================
   HENTAI HUB AN GAY  ·  v3.0 "PEARL CORE"
   Bản viết lại gọn của v2.0 — 1 file, 0 asset ngoài, chạy Delta X / Wave / Solara.

   Đã sửa so với v2.0:
   [P0] SaveConfig không còn JSONEncode function (State chỉ chứa config)
   [P0] Toàn bộ connection đi qua 1 wrapper -> Unload sạch thật
   [P0] Guard 1 instance: execute lần 2 tự unload bản cũ, không double hook
   [P0] Restore đủ: noclip / hitbox CanCollide / Atmosphere / GlobalShadows
   [P1] silent_key hoạt động (giữ phím mới silent aim)
   [P1] Loop tách tần số: aim RenderStep, ESP 20Hz, hitbox event-driven, move 5Hz
   [P1] RaycastParams dùng lại + wall check kín khoảng cách
   [P1] Config load có validate kiểu + clamp
   [P2] Bỏ dead code, tách State / Runtime

   Cách dùng: mở executor -> dán cả file -> Execute
   Bật/tắt menu: nút ⚙ góc phải, hoặc RightShift trên PC
========================================================================== ]]

if not game:IsLoaded() then game.Loaded:Wait() end

local Players  = game:GetService("Players")
local RS       = game:GetService("RunService")
local UIS      = game:GetService("UserInputService")
local TS       = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local HS       = game:GetService("HttpService")
local TPS      = game:GetService("TeleportService")

local LP = Players.LocalPlayer
while not LP do task.wait(0.1); LP = Players.LocalPlayer end

local BRAND   = "HENTAI HUB AN GAY"
local VERSION = "v3.0 CORE"
local GKEY    = "HentaiHubAnGay"
local FILE    = "HentaiHubAnGay.json"

local GENV = (type(getgenv) == "function") and getgenv() or {}

-- 1 instance duy nhất: bản cũ tự unload trước khi bản mới dựng (chống double hook)
if type(GENV[GKEY]) == "function" then pcall(GENV[GKEY]) end

local function Cam()
    return workspace.CurrentCamera
end

--============================================================================
-- 1. THEME
--============================================================================
local C = {
    bg     = Color3.fromRGB(8, 14, 19),
    panel  = Color3.fromRGB(12, 20, 27),
    surf   = Color3.fromRGB(19, 30, 39),
    surf2  = Color3.fromRGB(26, 42, 53),
    dark   = Color3.fromRGB(6, 10, 13),
    stroke = Color3.fromRGB(58, 82, 96),
    text   = Color3.fromRGB(231, 243, 247),
    sub    = Color3.fromRGB(124, 150, 164),
    aqua   = Color3.fromRGB(78, 226, 209),
    gold   = Color3.fromRGB(233, 199, 123),
    danger = Color3.fromRGB(255, 108, 118),
}

--============================================================================
-- 2. CONFIG SCHEMA + STATE
--    State CHỈ chứa dữ liệu serialize được. Runtime chứa object/hàm.
--============================================================================
local LIMIT = {                 -- clamp khi load config
    aim_fov = {10, 800}, aim_smooth = {1, 20},
    aura_range = {1, 80}, aura_speed = {0.03, 1},
    hitbox_size = {2, 60},
    speed = {8, 500}, jump = {20, 500}, fly_speed = {10, 400},
    spoof_ws = {8, 100}, spoof_jp = {30, 200},
    uiscale = {0.7, 1.3},
}

local State = {
    -- combat
    aim = false, aim_fov = 140, aim_smooth = 6, aim_part = "Head",
    aim_team = true, aim_wall = false, aim_hold = false, aim_key = "E",
    silent = false, silent_key = "Q",
    aura = false, aura_range = 18, aura_speed = 0.12,
    hitbox = false, hitbox_size = 12,
    -- visual
    esp = false, esp_box = true, esp_name = true, esp_hp = true, esp_dist = true,
    chams = false, fovcircle = true, fullbright = false, fpsboost = false,
    -- move
    speed = 16, jump = 50, infjump = false, noclip = false,
    fly = false, fly_speed = 60, antifling = true, antvoid = true,
    -- player
    god = false, antiafk = true,
    -- bypass
    antikick = true, acfilter = false, spoof = false, spoof_ws = 16, spoof_jp = 50,
    tpdef = false, acscript = false,
    -- ui
    ui_key = "RightShift", uiscale = 1, floatbtn = true, uiscale_label = "Vừa",
}

local R = {                     -- runtime, không bao giờ serialize
    alive = true,
    conns = {},
    hooks = {},
    esp = {}, cham = {},
    hitboxOrig = {}, noclipOrig = {},
    lightSaved = nil, fpsSaved = nil, atmoSaved = {},
    flyBV = nil, tpAnchor = nil, tpSkip = false,
    silentTarget = nil, auraAcc = 0,
    acLog = {}, zoomed = false,
    savedPos = nil,
}

--============================================================================
-- 3. UTIL
--============================================================================
local function New(class, props, parent)
    local o = Instance.new(class)
    if props then
        for k, v in pairs(props) do pcall(function() o[k] = v end) end
    end
    if parent then o.Parent = parent end
    return o
end
local function Corner(o, r) return New("UICorner", { CornerRadius = UDim.new(0, r) }, o) end
local function Stroke(o, col, tr, th)
    return New("UIStroke", { Color = col or C.stroke, Transparency = tr or 0.65, Thickness = th or 1 }, o)
end
local function Grad(o, c1, c2, rot)
    return New("UIGradient", { Color = ColorSequence.new(c1, c2), Rotation = rot or 0 }, o)
end
local function Tw(o, props, t)
    local tw = TS:Create(o, TweenInfo.new(t or 0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), props)
    tw:Play()
    return tw
end

-- pcall có log: không nuốt lỗi im lặng, mỗi lỗi chỉ warn 1 lần
local WARNED = {}
local function safe(name, fn, ...)
    local ok, err = pcall(fn, ...)
    if not ok and not WARNED[name] then
        WARNED[name] = true
        warn("[" .. BRAND .. "][" .. name .. "] " .. tostring(err))
    end
    return ok, err
end

local function KeyEnum(name)
    -- Enum.KeyCode[tên rác] sẽ throw, nên phải pcall: trả Unknown để mọi chỗ so sánh an toàn
    local ok, kc = pcall(function() return Enum.KeyCode[name or ""] end)
    if ok and kc then return kc end
    return Enum.KeyCode.Unknown
end

-- 1 cửa duy nhất cho mọi connection -> unload disconnect sạch
local function Bind(signal, fn)
    local c = signal:Connect(fn)
    R.conns[#R.conns + 1] = c
    return c
end

local RefreshList = {}
local function RefreshAll()
    for i = 1, #RefreshList do safe("refresh", RefreshList[i]) end
end

-- forward declare (dùng trong page, định nghĩa ở dưới)
local Notify, SaveConfig, LoadConfig, Unload, ScanAC, TPNearest, Rejoin

--============================================================================
-- 4. GUI SHELL
--============================================================================
local Gui = New("ScreenGui", {
    Name = "HetaiHubAnGay", ResetOnSpawn = false, IgnoreGuiInset = true,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 999,
})
if not (pcall(function() Gui.Parent = game:GetService("CoreGui") end)) or not Gui.Parent then
    Gui.Parent = LP:WaitForChild("PlayerGui")
end

local blur
safe("blur", function()
    local old = Lighting:FindFirstChild("HentaiHubBlur")
    if old then old:Destroy() end
    blur = Instance.new("BlurEffect")
    blur.Name = "HentaiHubBlur"
    blur.Size = 0
    blur.Parent = Lighting
end)

local Root = New("Frame", {
    Name = "Root", Size = UDim2.fromOffset(520, 336),
    Position = UDim2.new(0.5, 0, 0.5, 0), AnchorPoint = Vector2.new(0.5, 0.5),
    BackgroundColor3 = C.bg, BackgroundTransparency = 0.04,
    BorderSizePixel = 0, ClipsDescendants = true,
}, Gui)
Corner(Root, 16)
Stroke(Root, C.stroke, 0.5, 1)
Grad(Root, Color3.fromRGB(13, 23, 31), Color3.fromRGB(8, 13, 18), 90)

local uiScale = New("UIScale", { Scale = 1 }, Root)

local function UpdateScale()
    local cam = Cam()
    if not cam then return end
    local vp = cam.ViewportSize
    if vp.X <= 0 or vp.Y <= 0 then return end
    uiScale.Scale = math.clamp(math.min(vp.X / 570, vp.Y / 392), 0.6, 1.3) * (State.uiscale or 1)
end

-- topbar
local Top = New("Frame", {
    Size = UDim2.new(1, 0, 0, 46), BackgroundColor3 = C.panel,
    BackgroundTransparency = 0.15, BorderSizePixel = 0,
}, Root)
Corner(Top, 16)

local logo = New("Frame", { Size = UDim2.fromOffset(28, 28), Position = UDim2.fromOffset(12, 9), BackgroundColor3 = C.aqua, BorderSizePixel = 0 }, Top)
Corner(logo, 9); Grad(logo, C.aqua, C.gold, 45); Stroke(logo, Color3.fromRGB(255, 255, 255), 0.55, 1)
local logoIn = New("Frame", { Size = UDim2.new(1, -6, 1, -6), Position = UDim2.fromOffset(3, 3), BackgroundColor3 = C.bg, BackgroundTransparency = 0.12, BorderSizePixel = 0 }, logo)
Corner(logoIn, 7)
local logoZ = New("TextLabel", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "Z", Font = Enum.Font.GothamBlack, TextSize = 16, TextColor3 = C.aqua }, logoIn)
Grad(logoZ, C.aqua, C.gold, 90)

local brand = New("TextLabel", {
    Size = UDim2.new(1, -190, 0, 14), Position = UDim2.fromOffset(48, 8),
    BackgroundTransparency = 1, Text = BRAND, Font = Enum.Font.GothamBold,
    TextSize = 12, TextColor3 = C.text, TextXAlignment = Enum.TextXAlignment.Left,
    TextTruncate = Enum.TextTruncate.AtEnd,
}, Top)
Grad(brand, Color3.fromRGB(255, 255, 255), C.aqua, 0)
New("TextLabel", {
    Size = UDim2.new(1, -190, 0, 12), Position = UDim2.fromOffset(48, 23),
    BackgroundTransparency = 1, Text = VERSION .. "  ·  pearl core",
    Font = Enum.Font.GothamMedium, TextSize = 9, TextColor3 = C.sub,
    TextXAlignment = Enum.TextXAlignment.Left,
}, Top)

local closeBtn = New("TextButton", {
    Size = UDim2.fromOffset(26, 26), Position = UDim2.new(1, -36, 0, 10),
    BackgroundColor3 = C.surf, BackgroundTransparency = 0.2, BorderSizePixel = 0,
    Text = "×", Font = Enum.Font.GothamBold, TextSize = 16, TextColor3 = C.sub,
    AutoButtonColor = false,
}, Top)
Corner(closeBtn, 8); Stroke(closeBtn, C.stroke, 0.7, 1)

local Side = New("Frame", { Size = UDim2.new(0, 140, 1, -46), Position = UDim2.new(0, 0, 0, 46), BackgroundTransparency = 1 }, Root)
local sideList = New("Frame", { Size = UDim2.new(1, -18, 0, 0), Position = UDim2.fromOffset(11, 12), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1 }, Side)
New("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, sideList)

local Content = New("Frame", { Size = UDim2.new(1, -152, 1, -58), Position = UDim2.new(0, 140, 0, 46), BackgroundTransparency = 1, ClipsDescendants = true }, Root)
local pageTitle = New("TextLabel", {
    Size = UDim2.new(1, -12, 0, 16), Position = UDim2.fromOffset(2, 2), BackgroundTransparency = 1,
    Text = "COMBAT", Font = Enum.Font.GothamBold, TextSize = 12, TextColor3 = C.text,
    TextXAlignment = Enum.TextXAlignment.Left,
}, Content)
Grad(pageTitle, Color3.fromRGB(255, 255, 255), C.gold, 0)
local pageSub = New("TextLabel", {
    Size = UDim2.new(1, -12, 0, 12), Position = UDim2.fromOffset(2, 17), BackgroundTransparency = 1,
    Text = "aim / aura", Font = Enum.Font.GothamMedium, TextSize = 9, TextColor3 = C.sub,
    TextXAlignment = Enum.TextXAlignment.Left,
}, Content)
local PageHolder = New("Frame", { Size = UDim2.new(1, -8, 1, -36), Position = UDim2.fromOffset(0, 34), BackgroundTransparency = 1, ClipsDescendants = true }, Content)

-- nút nổi
local floatBtn = New("TextButton", {
    Size = UDim2.fromOffset(44, 44), Position = UDim2.new(1, -58, 0, 90),
    BackgroundColor3 = C.panel, BackgroundTransparency = 0.05, BorderSizePixel = 0,
    Text = "⚙", Font = Enum.Font.GothamBold, TextSize = 20, TextColor3 = C.aqua,
    AutoButtonColor = false, Visible = false,
}, Gui)
Corner(floatBtn, 14); Stroke(floatBtn, C.aqua, 0.55, 1)

--============================================================================
-- 5. NOTIFY
--============================================================================
local Toast = New("Frame", {
    Size = UDim2.fromOffset(200, 0), Position = UDim2.new(1, -12, 1, -14),
    AnchorPoint = Vector2.new(1, 1), AutomaticSize = Enum.AutomaticSize.Y,
    BackgroundTransparency = 1, ZIndex = 60,
}, Root)
New("UIListLayout", { Padding = UDim.new(0, 4), VerticalAlignment = Enum.VerticalAlignment.Bottom, SortOrder = Enum.SortOrder.LayoutOrder }, Toast)

function Notify(text, color)
    local box = New("Frame", {
        Size = UDim2.new(1, 0, 0, 26), BackgroundColor3 = C.panel,
        BackgroundTransparency = 0.05, BorderSizePixel = 0, ZIndex = 61,
    }, Toast)
    Corner(box, 8); Stroke(box, color or C.aqua, 0.55, 1)
    New("TextLabel", {
        Size = UDim2.new(1, -14, 1, 0), Position = UDim2.fromOffset(8, 0),
        BackgroundTransparency = 1, Text = tostring(text), Font = Enum.Font.GothamMedium,
        TextSize = 10, TextColor3 = color or C.text, TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 62,
    }, box)
    task.delay(2.2, function()
        if box and box.Parent then
            Tw(box, { BackgroundTransparency = 1 }, 0.25)
            task.delay(0.28, function() pcall(function() box:Destroy() end) end)
        end
    end)
    local kids = Toast:GetChildren()
    if #kids > 4 then pcall(function() kids[1]:Destroy() end) end
end

--============================================================================
-- 6. WIDGETS  (slider dùng 1 listener chung, không tạo conn mỗi widget)
--============================================================================
local SLIDERS = {}
local dragSlider = nil

local function Row(parent, h)
    local r = New("Frame", { Size = UDim2.new(1, 0, 0, h), BackgroundColor3 = C.surf, BackgroundTransparency = 0.35, BorderSizePixel = 0 }, parent)
    Corner(r, 9); Stroke(r, C.stroke, 0.82, 1)
    return r
end

local function Section(parent, text)
    local l = New("TextLabel", {
end

-- 6. WIDGETS  (slider dùng 1 listener chung, không tạo conn mỗi widget)
--============================================================================
local SLIDERS = {}
local dragSlider = nil

local function Row(parent, h)
    local r = New("Frame", { Size = UDim2.new(1, 0, 0, h), BackgroundColor3 = C.surf, BackgroundTransparency = 0.35, BorderSizePixel = 0 }, parent)
    Corner(r, 9); Stroke(r, C.stroke, 0.82, 1)
    return r
end

local function Section(parent, text)
    local l = New("TextLabel", {
        Size = UDim2.new(1, 0, 0, 16), BackgroundTransparency = 1, Text = text,
        Font = Enum.Font.GothamBold, TextSize = 9, TextColor3 = C.gold,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, parent)
    return l
end

local function Note(parent, text, color)
    local l = New("TextLabel", {
        Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundTransparency = 1, Text = text, Font = Enum.Font.GothamMedium,
        TextSize = 9, TextColor3 = color or C.sub, TextWrapped = true,
        TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
    }, parent)
    New("UIPadding", { PaddingTop = UDim.new(0, 1), PaddingBottom = UDim.new(0, 1) }, l)
    return l
end

local function Toggle(parent, label, key, cb)
    local row = Row(parent, 30)
    New("TextLabel", {
        Size = UDim2.new(1, -56, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1,
        Text = label, Font = Enum.Font.GothamMedium, TextSize = 11, TextColor3 = C.text,
        TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)
    local pill = New("Frame", { Size = UDim2.fromOffset(34, 18), Position = UDim2.new(1, -44, 0.5, -9), BackgroundColor3 = C.surf2, BorderSizePixel = 0 }, row)
    Corner(pill, 9); Stroke(pill, C.stroke, 0.6, 1)
    local knob = New("Frame", { Size = UDim2.fromOffset(14, 14), Position = UDim2.fromOffset(2, 2), BackgroundColor3 = C.sub, BorderSizePixel = 0 }, pill)
    Corner(knob, 7)
    local btn = New("TextButton", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "" }, row)

    local function paint()
        local on = State[key] and true or false
        pill.BackgroundColor3 = on and C.aqua or C.surf2
        knob.Position = UDim2.fromOffset(on and 18 or 2, 2)
        knob.BackgroundColor3 = on and C.dark or C.sub
    end
    Bind(btn.MouseButton1Click, function()
        State[key] = not State[key]
        paint()
        if cb then safe("cb", cb, State[key]) end
    end)
    RefreshList[#RefreshList + 1] = paint
    paint()
    return row
end

local function Slider(parent, label, key, min, max, step, fmt, cb)
    local row = Row(parent, 42)
    New("TextLabel", {
        Size = UDim2.new(1, -80, 0, 16), Position = UDim2.fromOffset(10, 5), BackgroundTransparency = 1,
        Text = label, Font = Enum.Font.GothamMedium, TextSize = 11, TextColor3 = C.text,
        TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)
    local valLbl = New("TextLabel", {
        Size = UDim2.fromOffset(62, 16), Position = UDim2.new(1, -72, 0, 5), BackgroundTransparency = 1,
        Text = "", Font = Enum.Font.Code, TextSize = 10, TextColor3 = C.aqua,
        TextXAlignment = Enum.TextXAlignment.Right,
    }, row)
    local track = New("Frame", { Size = UDim2.new(1, -20, 0, 5), Position = UDim2.new(0, 10, 1, -12), BackgroundColor3 = C.surf2, BorderSizePixel = 0 }, row)
    Corner(track, 3)
    local fill = New("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = C.aqua, BorderSizePixel = 0 }, track)
    Corner(fill, 3); Grad(fill, C.aqua, C.gold, 0)
    local hit = New("TextButton", { Size = UDim2.new(1, 0, 0, 24), Position = UDim2.new(0, 0, 1, -22), BackgroundTransparency = 1, Text = "" }, row)

    local rec = { track = track, fill = fill, key = key, min = min, max = max, step = step, fmt = fmt, cb = cb, valLbl = valLbl }
    rec.set = function(v)
        v = math.clamp(tonumber(v) or min, min, max)
        if step and step > 0 then v = math.floor((v - min) / step + 0.5) * step + min end
        v = math.floor(v * 100 + 0.5) / 100
        State[key] = v
        fill.Size = UDim2.fromScale((v - min) / math.max(max - min, 0.0001), 1)
        valLbl.Text = fmt and string.format(fmt, v) or tostring(v)
        if cb then safe("slide", cb, v) end
    end
    rec.paint = function() rec.set(State[key]) end
    SLIDERS[#SLIDERS + 1] = rec
    RefreshList[#RefreshList + 1] = rec.paint

    Bind(hit.InputBegan, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragSlider = rec
            local ax = track.AbsolutePosition.X
            local w = math.max(track.AbsoluteSize.X, 1)
            rec.set(min + (input.Position.X - ax) / w * (max - min))
        end
    end)
    rec.paint()
    return row
end

local function Dropdown(parent, label, key, options, cb)
    local row = Row(parent, 30)
    New("TextLabel", {
        Size = UDim2.new(1, -110, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1,
        Text = label, Font = Enum.Font.GothamMedium, TextSize = 11, TextColor3 = C.text,
        TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)
    local btn = New("TextButton", {
        Size = UDim2.fromOffset(88, 20), Position = UDim2.new(1, -96, 0.5, -10),
        BackgroundColor3 = C.surf2, BorderSizePixel = 0, Text = "", AutoButtonColor = false,
        Font = Enum.Font.GothamMedium, TextSize = 10, TextColor3 = C.aqua,
    }, row)
    Corner(btn, 6); Stroke(btn, C.stroke, 0.7, 1)

    local function paint() btn.Text = tostring(State[key]) end
    Bind(btn.MouseButton1Click, function()
        local idx = 1
        for i, v in ipairs(options) do if v == State[key] then idx = i end end
        State[key] = options[idx % #options + 1]
        paint()
        if cb then safe("cb", cb, State[key]) end
    end)
    RefreshList[#RefreshList + 1] = paint
    paint()
    return row
end

local function Keybind(parent, label, key, cb)
    local row = Row(parent, 30)
    New("TextLabel", {
        Size = UDim2.new(1, -100, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1,
        Text = label, Font = Enum.Font.GothamMedium, TextSize = 11, TextColor3 = C.text,
        TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)
    local btn = New("TextButton", {
        Size = UDim2.fromOffset(76, 20), Position = UDim2.new(1, -84, 0.5, -10),
        BackgroundColor3 = C.surf2, BorderSizePixel = 0, Text = tostring(State[key]),
        AutoButtonColor = false, Font = Enum.Font.Code, TextSize = 10, TextColor3 = C.gold,
    }, row)
    Corner(btn, 6); Stroke(btn, C.stroke, 0.7, 1)

    local listening = false
    Bind(btn.MouseButton1Click, function()
        listening = true
        btn.Text = "nhấn phím..."
    end)
    Bind(UIS.InputBegan, function(input)
        if not listening then return end
        if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
        listening = false
        local kc = input.KeyCode
        if kc ~= Enum.KeyCode.Unknown then State[key] = kc.Name end
        btn.Text = tostring(State[key])
        if cb then safe("cb", cb, State[key]) end
    end)
    RefreshList[#RefreshList + 1] = function() btn.Text = tostring(State[key]) end
    return row
end

local function Button(parent, label, fn, accent)
    local b = New("TextButton", {
        Size = UDim2.new(1, 0, 0, 28), BackgroundColor3 = accent or C.surf,
        BackgroundTransparency = 0.25, BorderSizePixel = 0, Text = label, AutoButtonColor = false,
        Font = Enum.Font.GothamBold, TextSize = 10, TextColor3 = C.text,
    }, parent)
    Corner(b, 8); Stroke(b, accent or C.stroke, 0.55, 1)
    Bind(b.MouseButton1Click, function()
        local ok, err = pcall(fn or function() end)
        if not ok then Notify("lỗi: " .. tostring(err):sub(1, 40), C.danger) end
    end)
    return b
end

--============================================================================
-- 7. PAGES + TABS
--============================================================================
local Pages, Tabs = {}, {}
local TAB_DEF = {
    { "combat", "COMBAT",  "aim / aura" },
    { "visual", "VISUAL",  "esp / sáng" },
    { "move",   "MOVE",    "speed / fly" },
    { "player", "PLAYER",  "danh sách" },
    { "bypass", "BYPASS",  "anti-cheat" },
    { "config", "CONFIG",  "lưu / nạp" },
}

local function MakePage(key, order)
    local page = New("ScrollingFrame", {
        Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0,
        ScrollBarThickness = 3, ScrollBarImageColor3 = C.aqua, ScrollBarImageTransparency = 0.4,
        CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
        ScrollingDirection = Enum.ScrollingDirection.Y, Visible = false,
    }, PageHolder)
    New("UIPadding", { PaddingRight = UDim.new(0, 8), PaddingBottom = UDim.new(0, 12) }, page)
    New("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, page)
    Pages[key] = page
    return page
end

local function SelectTab(key)
    for k, p in pairs(Pages) do p.Visible = (k == key) end
    for k, t in pairs(Tabs) do
        local on = (k == key)
        t.bar.Visible = on
        t.lbl.TextColor3 = on and C.text or C.sub
        t.bg.BackgroundTransparency = on and 0.15 or 1
    end
    for _, d in ipairs(TAB_DEF) do
        if d[1] == key then
            pageTitle.Text = d[2]
            pageSub.Text = d[3]
        end
    end
end

for i, d in ipairs(TAB_DEF) do
    local bg = New("TextButton", {
        Size = UDim2.new(1, 0, 0, 26), BackgroundColor3 = C.surf,
        BackgroundTransparency = 1, BorderSizePixel = 0, Text = "", AutoButtonColor = false,
        LayoutOrder = i,
    }, sideList)
    Corner(bg, 7)
    local bar = New("Frame", {
        Size = UDim2.fromOffset(2, 14), Position = UDim2.new(0, 0, 0.5, -7),
        BackgroundColor3 = C.aqua, BorderSizePixel = 0, Visible = false,
    }, bg)
    Corner(bar, 2); Grad(bar, C.aqua, C.gold, 90)
    local lbl = New("TextLabel", {
        Size = UDim2.new(1, -14, 1, 0), Position = UDim2.fromOffset(11, 0), BackgroundTransparency = 1,
        Text = d[2], Font = Enum.Font.GothamBold, TextSize = 9, TextColor3 = C.sub,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, bg)
    Tabs[d[1]] = { bg = bg, bar = bar, lbl = lbl }
    MakePage(d[1], i)
    Bind(bg.MouseButton1Click, function() SelectTab(d[1]) end)
end

--============================================================================
-- 8. WINDOW DRAG + SCALE + OPEN/CLOSE
--============================================================================
local function SetOpen(open)
    Root.Visible = open
    floatBtn.Visible = (not open) and State.floatbtn or false
    if open then
        UpdateScale()
        Tw(blur, { Size = 14 }, 0.25)
    else
        Tw(blur, { Size = 0 }, 0.2)
    end
end

do
    local dragging, dragStart, startPos
    Bind(Top.InputBegan, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = Root.Position
        end
    end)
    Bind(UIS.InputChanged, function(input)
        if dragSlider and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local t = dragSlider.track
            local w = math.max(t.AbsoluteSize.X, 1)
            dragSlider.set(dragSlider.min + (input.Position.X - t.AbsolutePosition.X) / w * (dragSlider.max - dragSlider.min))
            return
        end
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local d = input.Position - dragStart
            Root.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end)
    Bind(UIS.InputEnded, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
            dragSlider = nil
        end
    end)
    Bind(UIS.InputBegan, function(input)
        if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
        local kc = KeyEnum(State.ui_key)
        if kc ~= Enum.KeyCode.Unknown and input.KeyCode == kc then
            SetOpen(not Root.Visible)
        end
    end)
    Bind(closeBtn.MouseButton1Click, function() SetOpen(false) end)
    Bind(floatBtn.MouseButton1Click, function() SetOpen(true) end)

    -- kéo nút nổi
    local fdrag, fstart, fpos
    Bind(floatBtn.InputBegan, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            fdrag, fstart, fpos = true, input.Position, floatBtn.Position
        end
    end)
    Bind(UIS.InputChanged, function(input)
        if fdrag and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local d = input.Position - fstart
            floatBtn.Position = UDim2.new(fpos.X.Scale, fpos.X.Offset + d.X, fpos.Y.Scale, fpos.Y.Offset + d.Y)
        end
    end)
    Bind(UIS.InputEnded, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            fdrag = false
        end
    end)
end


--============================================================================
-- 9. HELPERS  (giữ trong Runtime, không nhét hàm vào State — fix #16)
--============================================================================
local RefreshPlayers, playerListHolder
local acLogBox
local ClearESP, ClearCham

local function GetHum()
    local ch = LP.Character
    return ch and ch:FindFirstChildOfClass("Humanoid")
end

local function GetHRP()
    local ch = LP.Character
    if not ch then return nil end
    return ch:FindFirstChild("HumanoidRootPart") or ch:FindFirstChild("UpperTorso") or ch:FindFirstChild("Torso")
end

local function GetHealth(plr)
    local ch = plr.Character
    local hum = ch and ch:FindFirstChildOfClass("Humanoid")
    if hum then return hum.Health, math.max(hum.MaxHealth, 1) end
    return 0, 100
end

-- phím có hợp lệ không (fix #14: key rác không bao giờ thành always-on)
local function Held(name)
    local kc = KeyEnum(name)
    if kc == Enum.KeyCode.Unknown then return false end
    return UIS:IsKeyDown(kc)
end

-- 1 RaycastParams dùng lại cho cả đời script (fix #12)
local AimParams = RaycastParams.new()
AimParams.FilterType = Enum.RaycastFilterType.Exclude
AimParams.IgnoreWater = true

-- fix #13: ray dài đúng bằng khoảng cách tới mục tiêu -> hit gì cũng là chắn thật
local function CanSee(part, char)
    local cam = Cam()
    if not cam then return true end
    local ignore = {}
    if LP.Character then ignore[#ignore + 1] = LP.Character end
    ignore[#ignore + 1] = cam
    AimParams.FilterDescendantsInstances = ignore
    local ok, res = pcall(function()
        return workspace:Raycast(cam.CFrame.Position, part.Position - cam.CFrame.Position, AimParams)
    end)
    if not ok then return true end
    return not (res and not res.Instance:IsDescendantOf(char))
end

local function FindTarget()
    local cam = Cam()
    if not cam then return nil end
    local vp = cam.ViewportSize
    if vp.X <= 0 or vp.Y <= 0 then return nil end
    local center = Vector2.new(vp.X / 2, vp.Y / 2)
    local best, bestD = nil, math.max(State.aim_fov, 1)

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then
            local ch = plr.Character
            local hum = ch and ch:FindFirstChildOfClass("Humanoid")
            local skipTeam = State.aim_team and LP.Team ~= nil and plr.Team == LP.Team
            if ch and hum and hum.Health > 0 and not skipTeam then
                local part = ch:FindFirstChild(State.aim_part) or ch:FindFirstChild("HumanoidRootPart")
                if part then
                    local sp, on = cam:WorldToViewportPoint(part.Position)
                    if on then
                        local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
                        if d < bestD and (not State.aim_wall or CanSee(part, ch)) then
                            best, bestD = part, d
                        end
                    end
                end
            end
        end
    end
    return best
end

--============================================================================
-- 10. HITBOX  (event-driven, không chạy mỗi frame — fix #11 + restore #4)
--============================================================================
local function RestoreHitbox(hrp)
    local o = R.hitboxOrig[hrp]
    if not o then return end
    R.hitboxOrig[hrp] = nil
    pcall(function()
        hrp.Size = o.Size
        hrp.Transparency = o.Transparency
        hrp.CanCollide = o.CanCollide
    end)
end

local function ApplyHitboxChar(char)
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    if State.hitbox then
        if not R.hitboxOrig[hrp] then
            R.hitboxOrig[hrp] = { Size = hrp.Size, Transparency = hrp.Transparency, CanCollide = hrp.CanCollide }
        end
        local s = State.hitbox_size
        pcall(function()
            hrp.Size = Vector3.new(s, s, s)
            hrp.Transparency = 0.6
            hrp.CanCollide = false
        end)
    else
        RestoreHitbox(hrp)
    end
end

local function ApplyHitboxAll()
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then ApplyHitboxChar(plr.Character) end
    end
end

--============================================================================
-- 11. ESP / CHAMS
--============================================================================
local function BuildESP(plr, char)
    local head = char:FindFirstChild("Head")
    if not head then return nil end
    local bb = New("BillboardGui", {
        Name = "HetaiESP", AlwaysOnTop = true, Size = UDim2.fromOffset(150, 46),
        StudsOffset = Vector3.new(0, 2.2, 0), Adornee = head, MaxDistance = 1200,
    }, head)
    local box = New("Frame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0 }, bb)
    Corner(box, 6)
    local stroke = Stroke(box, C.aqua, 0.15, 1.5)
    local nameLbl = New("TextLabel", {
        Size = UDim2.new(1, 0, 0, 12), Position = UDim2.fromOffset(0, -14), BackgroundTransparency = 1,
        Text = plr.Name, Font = Enum.Font.GothamBold, TextSize = 11, TextColor3 = C.text,
        TextStrokeTransparency = 0.4,
    }, bb)
    local hpBack = New("Frame", {
        Size = UDim2.new(1, 0, 0, 3), Position = UDim2.new(0, 0, 1, 3),
        BackgroundColor3 = C.dark, BorderSizePixel = 0,
    }, bb)
    local hpFill = New("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = C.aqua, BorderSizePixel = 0 }, hpBack)
    Grad(hpFill, C.danger, C.aqua, 0)
    local distLbl = New("TextLabel", {
        Size = UDim2.new(1, 0, 0, 11), Position = UDim2.new(0, 0, 1, 7), BackgroundTransparency = 1,
        Text = "", Font = Enum.Font.GothamMedium, TextSize = 10, TextColor3 = C.gold,
        TextStrokeTransparency = 0.5,
    }, bb)
    local sel
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if hrp then
        sel = New("SelectionBox", {
            Name = "HetaiBox", Adornee = hrp, LineThickness = 0.04,
            SurfaceTransparency = 1, Color3 = C.aqua,
        }, hrp)
    end
    return {
        billboard = bb, box = box, stroke = stroke, nameLbl = nameLbl,
        hpBack = hpBack, hpFill = hpFill, distLbl = distLbl, sel = sel, char = char,
    }
end

ClearESP = function(plr)
    local rec = R.esp[plr]
    if not rec then return end
    R.esp[plr] = nil
    for _, o in pairs(rec) do
        if typeof(o) == "Instance" then pcall(function() o:Destroy() end) end
    end
end

ClearCham = function(plr)
    local o = R.cham[plr]
    if not o then return end
    R.cham[plr] = nil
    pcall(function() o:Destroy() end)
end

local function UpdateESP()
    if not State.esp then
        if next(R.esp) ~= nil then
            for plr in pairs(R.esp) do ClearESP(plr) end
        end
        return
    end
    local myHRP = GetHRP()
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then
            local char = plr.Character
            local rec = R.esp[plr]
            if not char or not char:FindFirstChild("Head") then
                if rec then ClearESP(plr) end
            else
                if not rec or rec.char ~= char then
                    if rec then ClearESP(plr) end
                    rec = BuildESP(plr, char)
                    R.esp[plr] = rec
                end
                if rec then
                    local color = C.aqua
                    pcall(function()
                        if plr.TeamColor then color = plr.TeamColor.Color end
                    end)
                    if LP.Team and plr.Team and plr.Team == LP.Team then color = C.gold end
                    rec.stroke.Color = color
                    if rec.sel then rec.sel.Color3 = color end
                    rec.nameLbl.Visible = State.esp_name
                    rec.nameLbl.Text = plr.Name
                    rec.nameLbl.TextColor3 = color
                    rec.hpBack.Visible = State.esp_hp
                    local hp, maxhp = GetHealth(plr)
                    rec.hpFill.Size = UDim2.fromScale(math.clamp(hp / maxhp, 0, 1), 1)
                    rec.box.Visible = State.esp_box
                    rec.distLbl.Visible = State.esp_dist
                    local tHRP = char:FindFirstChild("HumanoidRootPart")
                    if myHRP and tHRP then
                        rec.distLbl.Text = tostring(math.floor((tHRP.Position - myHRP.Position).Magnitude)) .. "m"
                    else
                        rec.distLbl.Text = "?"
                    end
                end
            end
        end
    end
end

local function UpdateChams()
    if not State.chams then
        if next(R.cham) ~= nil then
            for plr in pairs(R.cham) do ClearCham(plr) end
        end
        return
    end
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then
            local char = plr.Character
            if char then
                local cur = R.cham[plr]
                if not cur or cur.Parent ~= char then
                    ClearCham(plr)
                    local hl = New("Highlight", {
                        Name = "HetaiCham", FillColor = C.aqua, FillTransparency = 0.55,
                        OutlineColor = C.aqua, OutlineTransparency = 0.2,
                        DepthMode = Enum.HighlightDepthMode.AlwaysOnTop,
                    }, char)
                    R.cham[plr] = hl
                end
            else
                ClearCham(plr)
            end
        end
    end
end

--============================================================================
-- 12. LIGHT / FPS  (lưu & trả lại đầy đủ — fix #4)
--============================================================================
local function SetFullbright(on)
    if on then
        if not R.lightSaved then
            R.lightSaved = {
                b = Lighting.Brightness, ct = Lighting.ClockTime,
                amb = Lighting.Ambient, oa = Lighting.OutdoorAmbient,
                fes = Lighting.FogStart, fee = Lighting.FogEnd,
                gs = Lighting.GlobalShadows,
            }
            R.atmoSaved = {}
            for _, v in ipairs(Lighting:GetChildren()) do
                if v:IsA("Atmosphere") then R.atmoSaved[v] = v.Density end
            end
        end
        pcall(function()
            Lighting.Brightness = 2.5
            Lighting.ClockTime = 14
            Lighting.Ambient = Color3.fromRGB(160, 160, 160)
            Lighting.OutdoorAmbient = Color3.fromRGB(160, 160, 160)
            Lighting.FogStart = 100000
            Lighting.FogEnd = 100000
            Lighting.GlobalShadows = false
            for v in pairs(R.atmoSaved) do
                if v.Parent then v.Density = 0 end
            end
        end)
    elseif R.lightSaved then
        local s = R.lightSaved
        R.lightSaved = nil
        pcall(function()
            Lighting.Brightness = s.b
            Lighting.ClockTime = s.ct
            Lighting.Ambient = s.amb
            Lighting.OutdoorAmbient = s.oa
            Lighting.FogStart = s.fes
            Lighting.FogEnd = s.fee
            Lighting.GlobalShadows = s.gs
        end)
        pcall(function()
            for v, d in pairs(R.atmoSaved) do
                if v.Parent then v.Density = d end
            end
        end)
        R.atmoSaved = {}
    end
end

local function SetFPSBoost(on)
    if on then
        pcall(function()
            if settings and settings().Rendering then
                if not R.fpsSaved then
                    R.fpsSaved = { q = settings().Rendering.QualityLevel, gs = Lighting.GlobalShadows }
                end
                settings().Rendering.QualityLevel = 1
            end
            Lighting.GlobalShadows = false
        end)
    elseif R.fpsSaved then
        local s = R.fpsSaved
        R.fpsSaved = nil
        pcall(function()
            if settings and settings().Rendering then settings().Rendering.QualityLevel = s.q end
            Lighting.GlobalShadows = s.gs
        end)
    end
end

--============================================================================
-- 13. FLY / NOCLIP  (đều có đường trả về — fix #4)
--============================================================================
local function StopFly()
    if R.flyBV then
        pcall(function() R.flyBV:Destroy() end)
        R.flyBV = nil
    end
    local hum = GetHum()
    if hum then pcall(function() hum.PlatformStand = false end) end
end

local function StartFly()
    local hrp, hum = GetHRP(), GetHum()
    if not hrp or not hum then return end
    StopFly()
    pcall(function()
        local bv = Instance.new("BodyVelocity")
        bv.Name = "HetaiFly"
        bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
        bv.Velocity = Vector3.zero
        bv.Parent = hrp
        R.flyBV = bv
        hum.PlatformStand = true
    end)
end

local function Noclip(on)
    local ch = LP.Character
    if not ch then return end
    for _, part in ipairs(ch:GetDescendants()) do
        if part:IsA("BasePart") then
            if on then
                if R.noclipOrig[part] == nil then R.noclipOrig[part] = part.CanCollide end
                part.CanCollide = false
            else
                local o = R.noclipOrig[part]
                if o ~= nil then pcall(function() part.CanCollide = o end) end
                R.noclipOrig[part] = nil
            end
        end
    end
end

--============================================================================
-- 14. ANTI-CHEAT HOOKS  (1 lần, có cờ tắt khi unload)
--============================================================================
local AC_PAT = {
    "anticheat", "anti_cheat", "anti-cheat", "detect", "report", "flag",
    "ban", "cheat", "exploit", "punish", "watchdog", "sentinel",
    "guardian", "security", "shield", "violation", "suspect", "hack",
}
local acNameCache = {}

local function NameIsAC(name)
    local c = acNameCache[name]
    if c ~= nil then return c end
    local low, hit = string.lower(name), false
    for i = 1, #AC_PAT do
        if string.find(low, AC_PAT[i], 1, true) then hit = true; break end
    end
    acNameCache[name] = hit
    return hit
end

local function PushACLog(text)
    table.insert(R.acLog, 1, text)
    while #R.acLog > 5 do table.remove(R.acLog) end
    if acLogBox and acLogBox.Parent then
        pcall(function() acLogBox.Text = table.concat(R.acLog, "\n") end)
    end
end

local HooksOn = false
local function SetupHooks()
    if HooksOn then return true end
    if type(hookmetamethod) ~= "function" or type(getnamecallmethod) ~= "function" then
        return false
    end
    local unpackFn = table.unpack or unpack
    HooksOn = pcall(function()
        local oldNamecall
        oldNamecall = hookmetamethod(game, "__namecall", function(self, ...)
            if not R.alive then return oldNamecall(self, ...) end
            local m = getnamecallmethod()
            local tgt = R.silentTarget

            if tgt and (m == "FindPartOnRay" or m == "FindPartOnRayWithIgnoreList"
                or m == "FindPartOnRayWithWhitelist" or m == "Raycast") then
                local a = { ... }
                local ok = pcall(function()
                    if m == "Raycast" then
                        local o = a[1]
                        if typeof(o) == "Vector3" then
                            a[2] = (tgt.Position - o).Unit * 900
                        end
                    else
                        local r = a[1]
                        if typeof(r) == "Ray" then
                            a[1] = Ray.new(r.Origin, (tgt.Position - r.Origin).Unit * 900)
                        end
                    end
                end)
                if ok then return oldNamecall(self, unpackFn(a)) end
            end

            if State.antikick and (m == "Kick" or m == "ClientKick") then
                PushACLog("chặn kick")
                return
            end

            if State.acfilter and m == "FireServer" then
                local blocked = false
                pcall(function()
                    if typeof(self) == "Instance" and self:IsA("RemoteEvent") and NameIsAC(self.Name) then
                        blocked = true
                        PushACLog("chặn: " .. self.Name)
                    end
                end)
                if blocked then return end
            end

            return oldNamecall(self, ...)
        end)

        local oldIndex
        oldIndex = hookmetamethod(game, "__index", function(self, key)
            if R.alive and State.spoof and (key == "WalkSpeed" or key == "JumpPower") then
                local ch = LP.Character
                local okHum = false
                pcall(function()
                    okHum = typeof(self) == "Instance" and self:IsA("Humanoid") and ch ~= nil and self.Parent == ch
                end)
                if okHum then
                    return (key == "WalkSpeed") and State.spoof_ws or State.spoof_jp
                end
            end
            return oldIndex(self, key)
        end)
    end)
    return HooksOn
end

--============================================================================
-- 15. MISC ACTIONS  (teleport / rejoin / quét script ac)
--============================================================================
local AC_ROOTS = { "PlayerScripts", "PlayerGui" }

function ScanAC()
    local found = 0
    local roots = { workspace, game:GetService("ReplicatedFirst") }
    for _, nm in ipairs(AC_ROOTS) do
        local holder = LP:FindFirstChild(nm)
        if holder then roots[#roots + 1] = holder end
    end
    for _, root in ipairs(roots) do
        for _, obj in ipairs(root:GetDescendants()) do
            if obj:IsA("LocalScript") then
                local nm = string.lower(obj.Name)
                if string.find(nm, "anti", 1, true) or string.find(nm, "detect", 1, true)
                    or string.find(nm, "cheat", 1, true) or string.find(nm, "guard", 1, true)
                    or string.find(nm, "sentinel", 1, true) or string.find(nm, "watchdog", 1, true) then
                    local ok = pcall(function()
                        if setreadonly then setreadonly(obj, false) end
                        obj.Disabled = true
                    end)
                    if ok then found = found + 1 end
                end
            end
        end
    end
    return found
end

function TPNearest()
    local hrp = GetHRP()
    if not hrp then return end
    local best, bestD = nil, math.huge
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then
            local tHRP = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
            if tHRP then
                local d = (tHRP.Position - hrp.Position).Magnitude
                if d < bestD then best, bestD = tHRP, d end
            end
        end
    end
    if best then
        R.tpSkip = true
        hrp.CFrame = best.CFrame * CFrame.new(0, 0, 4)
        Notify("Đã bay tới người gần nhất", C.aqua)
    else
        Notify("Không tìm thấy ai", C.danger)
    end
end

function Rejoin()
    pcall(function() TPS:TeleportToPlaceInstance(game.PlaceId, game.JobId, LP) end)
    Notify("Đang rejoin...", C.gold)
end

--============================================================================
-- 16. PAGE CONTENT
--============================================================================
do -- COMBAT
    local p = Pages["combat"]
    Section(p, "aimbot")
    Toggle(p, "Bật Aimbot", "aim")
    Slider(p, "Vòng ngắm (FOV)", "aim_fov", 40, 400, 10, "%.0f px")
    Slider(p, "Độ mượt (cao = chậm)", "aim_smooth", 1, 20, 1, "%.0f")
    Dropdown(p, "Khoá vào", "aim_part", { "Head", "Torso" })
    Toggle(p, "Bỏ qua đồng đội", "aim_team")
    Toggle(p, "Chỉ aim khi thấy", "aim_wall")
    Toggle(p, "Giữ phím mới aim", "aim_hold")
    Keybind(p, "Phím aim", "aim_key")

    Section(p, "silent aim")
    Toggle(p, "Silent Aim (đạn vào đầu)", "silent")
    Keybind(p, "Phím silent (giữ mới ăn)", "silent_key")
    Note(p, "Chỉ ăn với game ray phía client. Game ray trên server thì không ăn.", C.sub)

    Section(p, "kill aura")
    Toggle(p, "Bật Kill Aura", "aura")
    Slider(p, "Bán kính", "aura_range", 5, 60, 1, "%.0f studs")
    Slider(p, "Nhịp đánh", "aura_speed", 0.05, 0.8, 0.01, "%.2fs")
    Note(p, "Phải cầm tool/vũ khí thì aura mới kích hoạt.", C.sub)

    Section(p, "hitbox")
    Toggle(p, "Phóng to hitbox địch", "hitbox", function() ApplyHitboxAll() end)
    Slider(p, "Kích thước hitbox", "hitbox_size", 2, 30, 1, "%.0f", function()
        if State.hitbox then ApplyHitboxAll() end
    end)
end

do -- VISUAL
    local p = Pages["visual"]
    Section(p, "esp")
    Toggle(p, "Bật ESP", "esp")
    Toggle(p, "Khung bao", "esp_box")
    Toggle(p, "Tên", "esp_name")
    Toggle(p, "Thanh máu", "esp_hp")
    Toggle(p, "Khoảng cách", "esp_dist")

    Section(p, "render")
    Toggle(p, "Chams (xuyên tường)", "chams")
    Toggle(p, "Vòng FOV trên màn hình", "fovcircle")

    Section(p, "ánh sáng")
    Toggle(p, "Fullbright", "fullbright")
    Toggle(p, "FPS Boost", "fpsboost")
    Note(p, "Tắt là trả lại đúng cài đặt gốc của máy.", C.sub)
end

do -- MOVE
    local p = Pages["move"]
    Section(p, "tốc độ")
    Slider(p, "WalkSpeed", "speed", 8, 300, 1, "%.0f")
    Slider(p, "JumpPower", "jump", 30, 500, 5, "%.0f")
    Toggle(p, "Nhảy vô hạn", "infjump")
    Toggle(p, "Noclip (xuyên tường)", "noclip")

    Section(p, "fly")
    Toggle(p, "Bật Fly", "fly")
    Slider(p, "Tốc độ bay", "fly_speed", 20, 300, 5, "%.0f")
    Note(p, "PC: WASD + Space/Ctrl. Điện thoại: bay theo hướng camera.", C.sub)

    Section(p, "teleport")
    Button(p, "Bay tới người gần nhất", function() TPNearest() end)
    Button(p, "Lưu vị trí hiện tại", function()
        local hrp = GetHRP()
        if hrp then
            R.savedPos = { hrp.CFrame.Position.X, hrp.CFrame.Position.Y, hrp.CFrame.Position.Z }
            Notify("Đã lưu vị trí", C.aqua)
        else
            Notify("Chưa có nhân vật", C.danger)
        end
    end)
    Button(p, "Về vị trí đã lưu", function()
        local hrp, sp = GetHRP(), R.savedPos
        if hrp and sp then
            R.tpSkip = true
            hrp.CFrame = CFrame.new(Vector3.new(sp[1], sp[2], sp[3]))
            Notify("Đã quay về", C.aqua)
        else
            Notify("Chưa lưu vị trí nào", C.danger)
        end
    end)

    Section(p, "an toàn")
    Toggle(p, "Anti Fling", "antifling")
    Toggle(p, "Anti Void", "antvoid")
end

do -- PLAYER
    local p = Pages["player"]
    Section(p, "người chơi trong server")
    playerListHolder = New("Frame", {
        Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1,
    }, p)
    New("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, playerListHolder)
    Button(p, "Làm mới danh sách", function()
        if RefreshPlayers then RefreshPlayers() end
    end)

    Section(p, "bản thân")
    Toggle(p, "God Mode [LOCAL]", "god")
    Toggle(p, "Anti AFK", "antiafk")
    Button(p, "Rejoin server", function() Rejoin() end)
    Note(p, "God Mode chỉ có tác dụng phía client. Server tính máu thì vẫn chết được.", C.sub)
end

do -- BYPASS
    local p = Pages["bypass"]
    Note(p, "Bypass ở đây là né phát hiện phía client. Anti-cheat chạy hoàn toàn trên server thì không script client nào né được — nói thật trước cho khỏi tốn thời gian.", C.gold)

    Section(p, "chống kick / báo cáo")
    Toggle(p, "Anti-Kick (chặn lệnh Kick)", "antikick")
    Toggle(p, "Chặn remote anti-cheat", "acfilter")

    Section(p, "spoof chỉ số")
    Toggle(p, "Spoof WalkSpeed / JumpPower", "spoof")
    Slider(p, "WalkSpeed giả", "spoof_ws", 8, 100, 1, "%.0f")
    Slider(p, "JumpPower giả", "spoof_jp", 30, 200, 5, "%.0f")

    Section(p, "chống kéo về / script ac")
    Toggle(p, "Chống teleport-back", "tpdef")
    Toggle(p, "Tự tắt script anti-cheat client", "acscript")
    Button(p, "Quét & tắt ngay", function()
        local n = ScanAC()
        Notify("Đã tắt " .. tostring(n) .. " script", n > 0 and C.aqua or C.gold)
        if #R.acLog == 0 then PushACLog("quét: " .. tostring(n) .. " script") end
    end)

    Section(p, "log chặn")
    acLogBox = New("TextLabel", {
        Size = UDim2.new(1, 0, 0, 62), BackgroundColor3 = C.dark, BackgroundTransparency = 0.2,
        BorderSizePixel = 0, Text = "chưa chặn gì", Font = Enum.Font.Code, TextSize = 9,
        TextColor3 = C.sub, TextWrapped = true,
        TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
    }, p)
    Corner(acLogBox, 8); Stroke(acLogBox, C.stroke, 0.75, 1)
    New("UIPadding", { PaddingLeft = UDim.new(0, 6), PaddingTop = UDim.new(0, 4) }, acLogBox)

    Button(p, "Xoá log", function()
        R.acLog = {}
        if acLogBox then acLogBox.Text = "chưa chặn gì" end
        Notify("Đã xoá log", C.aqua)
    end)
end

do -- CONFIG
    local p = Pages["config"]
    Section(p, "giao diện")
    Dropdown(p, "Cỡ menu", "uiscale_label", { "Nhỏ", "Vừa", "Lớn" })
    Keybind(p, "Phím bật/tắt menu", "ui_key")
    Toggle(p, "Nút nổi trên màn hình", "floatbtn", function(v)
        floatBtn.Visible = (not Root.Visible) and v or false
    end)

    Section(p, "cấu hình")
    Button(p, "Lưu cấu hình", function() SaveConfig() end)
    Button(p, "Nạp cấu hình", function() LoadConfig() end, C.gold)

    Section(p, "về hub")
    Note(p, BRAND .. " " .. VERSION .. "\nUI vẽ 100% bằng code, không load asset ngoài nên chạy được trên Delta X / Wave / Solara.", C.sub)
    Button(p, "Unload hub", function() Unload() end, C.danger)
end

-- nhãn cỡ menu -> tỉ lệ
RefreshList[#RefreshList + 1] = function()
    if State.uiscale_label == "Nhỏ" then
        State.uiscale = 0.85
    elseif State.uiscale_label == "Lớn" then
        State.uiscale = 1.15
    else
        State.uiscale = 1
    end
    UpdateScale()
end

--============================================================================
-- 17. VÒNG FOV + PLAYER LIST
--============================================================================
local fovCircle = New("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
    Size = UDim2.fromOffset(280, 280), BackgroundTransparency = 1,
    BorderSizePixel = 0, Visible = false, ZIndex = 5,
}, Gui)
Corner(fovCircle, 999)
local fovStroke = Stroke(fovCircle, C.aqua, 0.35, 1.5)

local function UpdateFovCircle()
    local show = State.fovcircle and State.aim
    fovCircle.Visible = show
    if show then
        fovCircle.Size = UDim2.fromOffset(State.aim_fov * 2, State.aim_fov * 2)
    end
end

RefreshPlayers = function()
    if not playerListHolder or not playerListHolder.Parent then return end
    for _, ch in ipairs(playerListHolder:GetChildren()) do
        if ch:IsA("Frame") then ch:Destroy() end
    end
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then
            local row = New("Frame", {
                Size = UDim2.new(1, 0, 0, 28), BackgroundColor3 = C.surf,
                BackgroundTransparency = 0.25, BorderSizePixel = 0,
            }, playerListHolder)
            Corner(row, 8); Stroke(row, C.stroke, 0.8, 1)
            New("TextLabel", {
                Size = UDim2.new(1, -70, 1, 0), Position = UDim2.fromOffset(10, 0),
                BackgroundTransparency = 1, Text = plr.Name, Font = Enum.Font.GothamMedium,
                TextSize = 10, TextColor3 = C.text,
                TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
            }, row)
            local tp = New("TextButton", {
                Size = UDim2.fromOffset(52, 20), Position = UDim2.new(1, -60, 0, 4),
                BackgroundColor3 = C.surf2, BorderSizePixel = 0, Text = "TP",
                Font = Enum.Font.GothamBold, TextSize = 10, TextColor3 = C.aqua, AutoButtonColor = false,
            }, row)
            Corner(tp, 6); Stroke(tp, C.aqua, 0.7, 1)
            Bind(tp.MouseButton1Click, function()
                local myHRP = GetHRP()
                local tHRP = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
                if myHRP and tHRP then
                    R.tpSkip = true
                    myHRP.CFrame = tHRP.CFrame * CFrame.new(0, 0, 4)
                    Notify("TP tới " .. plr.Name, C.aqua)
                else
                    Notify("Người này chưa có nhân vật", C.danger)
                end
            end)
        end
    end
end

--============================================================================
-- 18. CONFIG SAVE / LOAD  (whitelist config — fix #1 + validate #15)
--============================================================================
local DEF = {}
for k, v in pairs(State) do DEF[k] = v end

local function Coerce(k, v)
    local d = DEF[k]
    if d == nil then return nil end
    local t = type(d)
    if t == "boolean" then
        return (type(v) == "boolean") and v or nil
    elseif t == "number" then
        v = tonumber(v)
        if not v or v ~= v then return nil end
        local lim = LIMIT[k]
        if lim then v = math.clamp(v, lim[1], lim[2]) end
        return v
    elseif t == "string" then
        if type(v) ~= "string" then return nil end
        if k == "aim_part" then
            if v ~= "Head" and v ~= "Torso" then return nil end
        elseif k == "uiscale_label" then
            if v ~= "Nhỏ" and v ~= "Vừa" and v ~= "Lớn" then return nil end
        elseif string.sub(k, -4) == "_key" or k == "ui_key" then
            if KeyEnum(v) == Enum.KeyCode.Unknown then return nil end
        end
        return v
    end
    return nil
end

function SaveConfig()
    local out = {}
    for k in pairs(DEF) do out[k] = State[k] end
    out.savedPos = R.savedPos
    local ok = pcall(function()
        writefile(FILE, HS:JSONEncode(out))
    end)
    if ok then
        Notify("Đã lưu cấu hình", C.aqua)
    else
        Notify("Executor không cho ghi file", C.danger)
    end
end

function LoadConfig()
    local ok = pcall(function()
        if type(isfile) ~= "function" or not isfile(FILE) then error("no config") end
        local data = HS:JSONDecode(readfile(FILE))
        if type(data) ~= "table" then error("bad config") end
        for k, v in pairs(data) do
            if k == "savedPos" then
                if type(v) == "table" and tonumber(v[1]) and tonumber(v[2]) and tonumber(v[3]) then
                    R.savedPos = { tonumber(v[1]), tonumber(v[2]), tonumber(v[3]) }
                end
            else
                local okv = Coerce(k, v)
                if okv ~= nil then State[k] = okv end
            end
        end
    end)
    RefreshAll()
    if ok then
        if State.hitbox then ApplyHitboxAll() end
        Notify("Đã nạp cấu hình", C.aqua)
    else
        Notify("Chưa có cấu hình để nạp", C.gold)
    end
end

--============================================================================
-- 19. UNLOAD  (disconnect hết + trả lại mọi thứ đã đổi — fix #3, #4)
--============================================================================
local function RestoreAll()
    for hrp in pairs(R.hitboxOrig) do RestoreHitbox(hrp) end
    if next(R.noclipOrig) ~= nil then Noclip(false) end
    StopFly()
    if R.lightSaved then SetFullbright(false) end
    if R.fpsSaved then SetFPSBoost(false) end
    for plr in pairs(R.esp) do ClearESP(plr) end
    for plr in pairs(R.cham) do ClearCham(plr) end
    R.silentTarget = nil
end

function Unload()
    if not R.alive then return end
    R.alive = false
    GENV[GKEY] = nil
    pcall(function() RS:UnbindFromRenderStep("HetaiAim") end)
    for _, c in ipairs(R.conns) do pcall(function() c:Disconnect() end) end
    R.conns = {}
    safe("restore", RestoreAll)
    pcall(function() if blur then blur:Destroy() end end)
    pcall(function() Gui:Destroy() end)
    print("[" .. BRAND .. "] unloaded")
end

--============================================================================
-- 20. LOOPS  (tách tần số — fix #6)
--============================================================================
local aimAcc = 0

local function OnRender(dt)
    if not R.alive then return end

    -- aim (chạy sau camera)
    if State.aim and (not State.aim_hold or Held(State.aim_key)) then
        local cam = Cam()
        local t = cam and FindTarget()
        if t then
            local goal = CFrame.new(cam.CFrame.Position, t.Position)
            cam.CFrame = cam.CFrame:Lerp(goal, math.clamp(1 / math.max(State.aim_smooth, 1), 0.02, 1))
        end
    end

    -- silent: chỉ khi bật VÀ giữ đúng phím (fix #2)
    aimAcc = aimAcc + dt
    if aimAcc >= 0.033 then
        aimAcc = 0
        if State.silent and Held(State.silent_key) then
            R.silentTarget = FindTarget()
        else
            R.silentTarget = nil
        end
    end

    -- fly điều khiển
    if State.fly then
        if not R.flyBV or not R.flyBV.Parent then StartFly() end
        if R.flyBV and R.flyBV.Parent then
            local cam = Cam()
            local dir = Vector3.zero
            if cam then
                local cf = cam.CFrame
                if UIS.KeyboardEnabled then
                    if UIS:IsKeyDown(Enum.KeyCode.W) then dir = dir + cf.LookVector end
                    if UIS:IsKeyDown(Enum.KeyCode.S) then dir = dir - cf.LookVector end
                    if UIS:IsKeyDown(Enum.KeyCode.A) then dir = dir - cf.RightVector end
                    if UIS:IsKeyDown(Enum.KeyCode.D) then dir = dir + cf.RightVector end
                    if UIS:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.new(0, 1, 0) end
                    if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then dir = dir - Vector3.new(0, 1, 0) end
                else
                    dir = cf.LookVector
                end
            end
            if dir.Magnitude > 0.05 then
                R.flyBV.Velocity = dir.Unit * State.fly_speed
            else
                R.flyBV.Velocity = Vector3.zero
            end
        end
    elseif R.flyBV then
        StopFly()
    end
end

pcall(function()
    RS:BindToRenderStep("HetaiAim", Enum.RenderPriority.Camera.Value + 1, OnRender)
end)

-- ESP / chams 20Hz
task.spawn(function()
    while R.alive do
        task.wait(0.05)
        if not R.alive then break end
        safe("esp", UpdateESP)
        safe("cham", UpdateChams)
        safe("fov", UpdateFovCircle)
    end
end)

-- di chuyển / combat / môi trường 20Hz (noclip 5Hz, quét ac 3s)
local fbApplied, fpsApplied = false, false
local auras = 0
local slowTick, acTimer = 0, 0

task.spawn(function()
    while R.alive do
        task.wait(0.05)
        if not R.alive then break end
        local hum, hrp, ch = GetHum(), GetHRP(), LP.Character
        slowTick = slowTick + 0.05
        acTimer = acTimer + 0.05

        if hum and hum.Parent then
            pcall(function()
                hum.WalkSpeed = State.speed
                hum.UseJumpPower = true
                hum.JumpPower = State.jump
            end)
            if State.god and hum.Health < hum.MaxHealth then
                pcall(function() hum.Health = hum.MaxHealth end)
            end
        end

        -- noclip 5Hz cho nhẹ máy
        if slowTick >= 0.2 then
            slowTick = 0
            if State.noclip then
                safe("noclip", Noclip, true)
            elseif next(R.noclipOrig) ~= nil then
                safe("noclip", Noclip, false)
            end
            -- tự tắt script ac mỗi 3 giây
            if State.acscript and acTimer >= 3 then
                acTimer = 0
                local ok2, n = pcall(ScanAC)
                if ok2 and type(n) == "number" and n > 0 then PushACLog("tắt " .. tostring(n) .. " script ac") end
            end
        end

        -- kill aura
        if State.aura and ch and hrp then
            auras = auras + 0.05
            if auras >= State.aura_speed then
                auras = 0
                local tool = ch:FindFirstChildOfClass("Tool")
                if tool then
                    for _, plr in ipairs(Players:GetPlayers()) do
                        if plr ~= LP and plr.Character then
                            local tHRP = plr.Character:FindFirstChild("HumanoidRootPart")
                            local tHum = plr.Character:FindFirstChildOfClass("Humanoid")
                            if tHRP and tHum and tHum.Health > 0
                                and (tHRP.Position - hrp.Position).Magnitude <= State.aura_range then
                                pcall(function() tool:Activate() end)
                            end
                        end
                    end
                end
            end
        else
            auras = 0
        end

        -- anti fling / anti void
        if hrp then
            if State.antifling then
                pcall(function()
                    for _, v in ipairs(hrp:GetChildren()) do
                        if v:IsA("BodyAngularVelocity") or (v:IsA("BodyVelocity") and v.Name ~= "HetaiFly") then
                            v:Destroy()
                        end
                    end
                    if hrp.AssemblyAngularVelocity.Magnitude > 60 then
                        hrp.AssemblyAngularVelocity = Vector3.zero
                    end
                end)
            end
            if State.antvoid and hrp.Position.Y < -60 then
                pcall(function()
                    hrp.CFrame = CFrame.new(hrp.Position + Vector3.new(0, 120, 0))
                end)
            end
            if State.tpdef then
                pcall(function()
                    if R.tpSkip then
                        R.tpSkip = false
                        R.tpAnchor = hrp.CFrame
                    elseif not R.tpAnchor then
                        R.tpAnchor = hrp.CFrame
                    elseif (hrp.Position - R.tpAnchor.Position).Magnitude > 45 then
                        hrp.CFrame = R.tpAnchor
                        PushACLog("chặn teleport-back")
                    else
                        R.tpAnchor = hrp.CFrame
                    end
                end)
            end
        end

        -- fullbright / fps: chỉ đổi khi state đổi
        if State.fullbright ~= fbApplied then
            fbApplied = State.fullbright
            safe("fullbright", SetFullbright, fbApplied)
        end
        if State.fpsboost ~= fpsApplied then
            fpsApplied = State.fpsboost
            safe("fps", SetFPSBoost, fpsApplied)
        end
    end
end)

--============================================================================
-- 21. SỰ KIỆN NHÂN VẬT / NGƯỜI CHƠI
--============================================================================
local function WatchPlayer(plr)
    if plr == LP then return end
    Bind(plr.CharacterAdded, function(ch)
        task.spawn(function()
            if ch:WaitForChild("HumanoidRootPart", 10) then ApplyHitboxChar(ch) end
        end)
    end)
    Bind(plr.CharacterRemoving, function()
        if R.esp[plr] then ClearESP(plr) end
        if R.cham[plr] then ClearCham(plr) end
        for part in pairs(R.hitboxOrig) do
            if not part.Parent then R.hitboxOrig[part] = nil end
        end
    end)
end

for _, plr in ipairs(Players:GetPlayers()) do WatchPlayer(plr) end

-- nhân vật mình respawn: bỏ bảng noclip cũ sang part mới
Bind(LP.CharacterAdded, function()
    R.noclipOrig = {}
    R.tpAnchor = nil
    task.delay(0.5, function() if State.hitbox then ApplyHitboxAll() end end)
end)

Bind(Players.PlayerAdded, function(plr)
    WatchPlayer(plr)
    task.delay(0.3, function() if R.alive then pcall(RefreshPlayers) end end)
end)

Bind(Players.PlayerRemoving, function(plr)
    if R.esp[plr] then ClearESP(plr) end
    if R.cham[plr] then ClearCham(plr) end
    task.delay(0.3, function() if R.alive then pcall(RefreshPlayers) end end)
end)

-- chống AFK + nhảy vô hạn
Bind(LP.Idled, function()
    if State.antiafk then
        pcall(function()
            local vu = game:GetService("VirtualUser")
            vu:CaptureController()
            vu:ClickButton2(Vector2.new())
        end)
    end
end)

Bind(UIS.JumpRequest, function()
    if State.infjump then
        local hum = GetHum()
        if hum then pcall(function() hum:ChangeState(Enum.HumanoidStateType.Jumping) end) end
    end
end)

--============================================================================
-- 22. KHỞI ĐỘNG
--============================================================================
Bind(Cam() and Cam():GetPropertyChangedSignal("ViewportSize") or UIS.Changed, function() UpdateScale() end)

GENV[GKEY] = Unload
pcall(SetupHooks)
UpdateScale()
SelectTab("combat")
pcall(RefreshPlayers)
RefreshAll()
ApplyHitboxAll()

Notify(BRAND .. " " .. VERSION .. " đã load", C.aqua)
task.delay(0.8, function()
    if R.alive and not HooksOn then
        Notify("Thiếu hookmetamethod — silent/anti-kick tắt", C.gold)
    end
end)

print("[" .. BRAND .. "] " .. VERSION .. " loaded | hooks=" .. tostring(HooksOn))

