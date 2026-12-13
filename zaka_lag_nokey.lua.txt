--[[
    ══════════════════════════════════════════════════════════════════
      SCRIPT FIX LAG  ·  DUY  ·  v3.3 (NO KEY)
      Tác giả: Duy
      ----------------------------------------------------------------
      Bản rút gọn: CHỈ fix lag + hiệu ứng + xi măng + phông chữ.
      Không có Auto Farm / Teleport / Player chỉnh tốc độ.

      MODULE:
        M1 Services & Util
                M3 State
        M4 Lag Fix (100/90/70/50/20% · xóa đồ họa · xi măng · từng loại fx)
        M5 GUI (theme neon tím–xanh · khôi phục như v2.1)
        M5b Font (đậm nghiêng · đổi font menu + UI game)
        M5c Shader (Full HD · mưa · nước · bloom)
        M5d Sấm sét (1–3s · đánh đất / trên trời)
        M4d Tuyết phủ mặt đất (đất/đá/cây trắng xoá · chỉ máy bạn thấy)
        M6 Main + loop
      ══════════════════════════════════════════════════════════════════
]]

--==================================================================
-- M1 · SERVICES & UTIL
--==================================================================
local Players      = game:GetService("Players")
local Workspace    = game:GetService("Workspace")
local Lighting     = game:GetService("Lighting")
local UIS          = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService   = game:GetService("RunService")

local LP    = Players.LocalPlayer
local clock = os.clock

local function setStatus(t) end

--==================================================================
-- M1b · UTIL (file/json/asset)
--==================================================================
-- NỀN MEDIA (Roblox chỉ nhận asset ID nội bộ, không nhận link ngoài)
-- 1) VIDEO_ID: ID video đã upload lên Roblox (nếu có)
-- 2) SPRITE_ID: ID ảnh sprite-sheet 8x8 (64 khung) -> phát như video, lặp vô hạn
-- Để trống cả hai = nền động dải màu
local VIDEO_ID  = ""
local SPRITE_ID = ""
local SPRITE_COLS, SPRITE_ROWS = 8, 8
local SPRITE_W, SPRITE_H = 96, 128
local SPRITE_FPS = 8
-- 3) SPRITE_FILE: đường dẫn file ảnh trên máy (dùng getcustomasset của executor,
--    KHÔNG cần upload lên Roblox). VD: "/sdcard/Download/menu_bg.png"
local SPRITE_FILE = ""


-- (key system removed — vào thẳng menu, không cần key)

local function readFileSafe(p)
    local ok, res = pcall(function() return readfile(p) end)
    if ok then return res end
    return nil
end
local function writeFileSafe(p, d)
    pcall(function() writefile(p, d) end)
end
-- lấy asset từ file trên máy (nếu executor hỗ trợ getcustomasset)
local function localAsset(path)
    if path == "" then return nil end
    local ok, res = pcall(function() return getcustomasset(path) end)
    if ok and type(res) == "string" and #res > 0 then return res end
    return nil
end

local function decode(s)
    local ok, res = pcall(function()
        return game:GetService("HttpService"):JSONDecode(s)
    end)
    if ok then return res end
    return nil
end

--==================================================================
-- M3 · STATE
--==================================================================
local S = {
    lagLevel = 0, decorLevel = 0,
    lagAura = false, lagSlash = false, lagSmoke = false,
    lagCement = false, lagBloom = false, lagShadow = false, lagGfx = false,
    skyOff = true,
    unlockFps = false,
    mapKill = false, noclip = false, xmasTree = false,
    shaderOn = false, shaderPreset = "sunset",
    thunderOn = true, thunderGround = true, thunderSky = true, thunderRate = "std",
    shaderSnow = false, shaderSnowMap = false, shaderSnowGround = false,
    shaderRain = true, shaderWater = true, shaderBloom = true,
    shaderSun = true, shaderAtmos = true, shaderColor = true, shaderHD = true,
    aimOn = false, aimPin = false, aimPlayers = false, aimSmooth = true,
    fontName = "bold", fontGame = false,
    status = "Chờ lệnh", running = false,
}

local function status(t)
    S.status = tostring(t)
end
setStatus = status

--==================================================================
-- M4 · LAG FIX
--==================================================================
local Lag = {}

local LAG_PARTICLE = {
    ParticleEmitter = true, Smoke = true, Fire = true,
    Sparkles = true, Trail = true, Beam = true, Explosion = true,
}

local seenFx     = setmetatable({}, { __mode = "k" })
local hiddenMap  = {}
local cementLst  = {}
local cementSeen = setmetatable({}, { __mode = "k" })
local lightSaved = nil
local skySaved = nil
local qualSaved  = nil
local waterSaved = nil          -- độ trong của nước (terrain) trước khi xóa đồ họa
local texSeen    = setmetatable({}, { __mode = "k" })

local charModels = {}
local function rebuildChars()
    local t = {}
    for _, p in ipairs(Players:GetPlayers()) do
        if p.Character then t[p.Character] = true end
    end
    charModels = t
end
rebuildChars()
Players.PlayerAdded:Connect(function() task.defer(rebuildChars) end)
Players.PlayerRemoving:Connect(function() task.defer(rebuildChars) end)
LP.CharacterAdded:Connect(function() task.wait(0.5) rebuildChars() end)

local function inCharacter(inst)
    local node = inst
    for _ = 1, 16 do
        node = node.Parent
        if not node then return false end
        if charModels[node] then return true end
    end
    return false
end

local function walk(fn, shouldStop)
    task.spawn(function()
        local stack = { Workspace }
        local t0 = clock()
        while #stack > 0 do
            if shouldStop and shouldStop() then break end
            local node = table.remove(stack)
            local ok, kids = pcall(function() return node:GetChildren() end)
            if ok then
                for i = 1, #kids do
                    local c = kids[i]
                    pcall(fn, c)
                    stack[#stack + 1] = c
                end
            end
            if clock() - t0 > 0.012 then
                task.wait()
                t0 = clock()
            end
        end
    end)
end

local function killFx(inst)
    if not inst or not inst.Parent then return end
    if seenFx[inst] then return end
    seenFx[inst] = true
    if inst.ClassName == "Explosion" then
        pcall(function() inst.Visible = false end)
    else
        pcall(function() inst.Enabled = false end)
    end
end

function Lag.restoreFx()
    for inst in pairs(seenFx) do
        pcall(function()
            if inst.Parent and inst.Enabled == false then inst.Enabled = true end
        end)
    end
    seenFx = setmetatable({}, { __mode = "k" })
end

function Lag.applyTypes()
    walk(function(c)
        if LAG_PARTICLE[c.ClassName] then killFx(c) end
    end, function() return not (S.lagAura or S.lagSlash or S.lagSmoke) end)
end

-- Xóa đồ họa 100%: cho mặt nước trong suốt (terrain không ẩn được như part)
function Lag.hideWater()
    local ok, t = pcall(function() return Workspace:FindFirstChildOfClass("Terrain") end)
    if not ok or not t then return end
    if waterSaved == nil then
        local ok2, v = pcall(function() return t.WaterTransparency end)
        waterSaved = ok2 and v or 0
    end
    pcall(function() t.WaterTransparency = 1 end)
end

function Lag.restoreWater()
    if waterSaved == nil then return end
    local ok, t = pcall(function() return Workspace:FindFirstChildOfClass("Terrain") end)
    if ok and t then pcall(function() t.WaterTransparency = waterSaved end) end
    waterSaved = nil
end

-- Xóa đồ họa 100%: giấu bầu trời game (dùng lại skySaved của cụm cũ)
function Lag.killSky()
    for _, v in ipairs(Lighting:GetChildren()) do
        if v:IsA("Sky") then
            if not skySaved then skySaved = v end
            pcall(function() v.Parent = nil end)
        end
    end
end

-- Xóa đồ họa 100%: tắt TOÀN BỘ fx (không phụ thuộc công tắc lẻ)
function Lag.killAllFx()
    walk(function(c)
        if LAG_PARTICLE[c.ClassName] then killFx(c) end
    end, function() return S.lagLevel < 100 end)
end

-- Xóa đồ họa 100%: tắt decal/texture dán trên vật thể còn sót
function Lag.killTex()
    walk(function(c)
        if c:IsA("Decal") or c:IsA("Texture") then
            if not texSeen[c] then
                texSeen[c] = true
                pcall(function() c.Transparency = 1 end)
            end
        end
    end, function() return S.lagLevel < 100 end)
end

function Lag.restoreTex()
    for inst in pairs(texSeen) do
        pcall(function()
            if inst.Parent then inst.Transparency = 0 end
        end)
    end
    texSeen = setmetatable({}, { __mode = "k" })
end

function Lag.hideDecor(pct)
    Lag.restoreDecor()
    S.decorLevel = pct
    if pct <= 0 then return end
    local n = 0
    local xf = Workspace:FindFirstChild("ZAKA_XmasTrees")
    walk(function(c)
        if c:IsA("BasePart") and not c:IsA("Terrain") and not inCharacter(c) then
            local inXmas = false
            if xf then pcall(function() inXmas = c:IsDescendantOf(xf) end) end
            if not inXmas then
                local p = c.Position
                local h = math.abs(math.floor(p.X * 3.7) * 73856093
                    + math.floor(p.Y * 5.3) * 19349663
                    + math.floor(p.Z * 7.1) * 83492791) % 100
                if h < pct and hiddenMap[c] == nil then
                    local tr = 0
                    pcall(function() tr = c.Transparency end)
                    hiddenMap[c] = tr
                    if pcall(function() c.Transparency = 1 end) then n = n + 1 end
                end
            end
        end
    end, function() return S.decorLevel ~= pct end)
    if n > 0 then status("Giảm đồ trang trí " .. pct .. "%: ẩn " .. n .. " món") end
end

function Lag.restoreDecor()
    for p, tr in pairs(hiddenMap) do
        pcall(function() p.Transparency = tr end)
    end
    hiddenMap = {}
end

local function grayize(p)
    if cementSeen[p] or p:IsA("Terrain") then return end
    cementSeen[p] = true
    pcall(function()
        local mat, col, ref = p.Material, p.Color, p.Reflectance
        cementLst[#cementLst + 1] = { inst = p, mat = mat, col = col, ref = ref }
        p.Material = Enum.Material.Concrete
        p.Reflectance = 0
        local g = 0.5 + ((p.Size.X * 7 + p.Size.Y * 13) % 10) * 0.005
        p.Color = Color3.new(g, g, g)
    end)
end

function Lag.cementTick()
    if not S.lagCement then return end
    local char = LP.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local ok, parts = pcall(function()
        return Workspace:GetPartBoundsInRadius(root.Position, 520)
    end)
    if not ok or not parts then return end
    local t0 = clock()
    for i = 1, #parts do
        if not S.lagCement then return end
        grayize(parts[i])
        if i % 150 == 0 and clock() - t0 > 0.012 then
            task.wait()
            t0 = clock()
        end
    end
end

function Lag.restoreCement()
    for i = #cementLst, 1, -1 do
        local e = cementLst[i]
        pcall(function()
            e.inst.Material = e.mat
            e.inst.Color = e.col
            e.inst.Reflectance = e.ref
        end)
        cementLst[i] = nil
    end
    cementSeen = setmetatable({}, { __mode = "k" })
end

local function isShaderFx(o)
    local ok, v = pcall(function() return o:GetAttribute("ZakaShader") end)
    return ok and v == true
end

function Lag.applyLight()
    if not lightSaved then
        lightSaved = {
            shadows = Lighting.GlobalShadows,
            diff = Lighting.EnvironmentDiffuseScale,
            spec = Lighting.EnvironmentSpecularScale,
        }
    end
    for _, o in ipairs(Lighting:GetChildren()) do
        if o:IsA("PostEffect") and not isShaderFx(o) then pcall(function() o.Enabled = false end) end
        if o:IsA("Atmosphere") and not isShaderFx(o) then pcall(function() o.Density = 0 o.Haze = 0 end) end
    end
    pcall(function()
        Lighting.GlobalShadows = false
        Lighting.EnvironmentDiffuseScale = 0
        Lighting.EnvironmentSpecularScale = 0
    end)
end

function Lag.restoreLight()
    if lightSaved then
        pcall(function()
            Lighting.GlobalShadows = lightSaved.shadows
            Lighting.EnvironmentDiffuseScale = lightSaved.diff
            Lighting.EnvironmentSpecularScale = lightSaved.spec
        end)
        lightSaved = nil
    end
    for _, o in ipairs(Lighting:GetChildren()) do
        if o:IsA("PostEffect") and not isShaderFx(o) then pcall(function() o.Enabled = true end) end
    end
end

function Lag.applyGraphics(level)
    pcall(function()
        local r = settings().Rendering
        if not qualSaved then qualSaved = r.QualityLevel end
        if level == "low" then
            r.QualityLevel = Enum.QualityLevel.Level01
        else
            r.QualityLevel = qualSaved or Enum.QualityLevel.Level10
        end
    end)
    pcall(function()
        local ugs = UserSettings():GetService("UserGameSettings")
        ugs.SavedQualityLevel = (level == "low")
            and Enum.SavedQualitySetting.QualityLevel1
            or Enum.SavedQualitySetting.QualityLevel10
    end)
end

function Lag.unlockFps()
    local ok = pcall(function() setfpscap(240) end)
    S.unlockFps = ok
    status(ok and "Đã mở khóa FPS (240)" or "Executor không hỗ trợ setfpscap")
end

-- PRESET MÁY YẾU: đúng danh sách người dùng yêu cầu
--   -40% chi tiết môi trường, -60% hiệu ứng, xóa bầu trời, giảm ánh sáng, đồ họa thấp nhất
function Lag.applyWeakPreset()
    S.lagLevel = 60

    -- 1) ẩn 40% vật thể môi trường
    Lag.hideDecor(40)

    -- 2) tắt 60% hiệu ứng (cứ 10 cái tắt 6)
    local idx = 0
    walk(function(c)
        if LAG_PARTICLE[c.ClassName] then
            idx = idx + 1
            if (idx % 10) < 6 then killFx(c) end
        end
    end)

    -- 3) xóa bầu trời
    local sky = Lighting:FindFirstChildOfClass("Sky")
    if sky then
        skySaved = skySaved or sky
        pcall(function() sky.Parent = nil end)
    end

    -- 4) giảm ánh sáng / hậu kỳ + 5) hạ đồ họa
    Lag.applyLight()
    Lag.applyGraphics("low")

    status("Máy yếu: -40% cảnh · -60% fx · bỏ trời")
end

function Lag.applyLevel(pct)
    S.lagLevel = pct
    if pct <= 0 then Lag.restoreAll() return end

    -- mức 100% = XÓA ĐỒ HỌA SẠCH: ẩn hết vật thể + tắt hết fx + bỏ trời + nước trong
    if pct >= 100 then
        Lag.hideDecor(100)
        Lag.killAllFx()
        Lag.killTex()
        Lag.hideWater()
        Lag.killSky()
        Lag.applyLight()
        Lag.applyGraphics("low")
        status("Xóa đồ họa 100%")
        return
    end

    Lag.hideDecor(pct)
    Lag.applyTypes()
    if pct >= 50 then Lag.applyLight() end
    if pct >= 70 then Lag.applyGraphics("low") end
    status("Fix Lag " .. pct .. "%")
end

function Lag.restoreAll()
    S.lagLevel, S.decorLevel = 0, 0
    S.lagAura, S.lagSlash, S.lagSmoke = false, false, false
    S.lagCement, S.lagBloom, S.lagShadow, S.lagGfx = false, false, false, false
    Lag.restoreFx()
    Lag.restoreDecor()
    Lag.restoreCement()
    Lag.restoreTex()
    Lag.restoreWater()
    Lag.restoreLight()
    Lag.applyGraphics("normal")
    if skySaved then
        pcall(function() skySaved.Parent = Lighting end)
        skySaved = nil
    end
    status("Đã khôi phục đồ họa gốc")
end

--==================================================================
-- M4c · XÓA BẦU TRỜI (skybox)  ·  chỉ máy bạn thấy
--==================================================================
local SkyKill = {}
local skyStore = nil
local skyOrig = nil
local skyEnv = nil
local skyLast = 0
local NO_SKY_NAME = "ZAKA_NoSky"

function SkyKill.apply()
    -- 1) giấu Sky của game (không destroy để còn phục hồi)
    for _, v in ipairs(Lighting:GetChildren()) do
        if v:IsA("Sky") and v.Name ~= NO_SKY_NAME then
            skyStore = skyStore or {}
            if not skyStore[v] then
                skyStore[v] = true
                if not skyOrig then skyOrig = v end
            end
            pcall(function() v.Parent = nil end)
        end
    end
    -- 2) Sky rỗng: 6 mặt để trống -> engine không vẽ gì -> nền đen sạch
    local s = Lighting:FindFirstChild(NO_SKY_NAME)
    if s and s.Parent ~= Lighting then
        pcall(function() s:Destroy() end)
        s = nil
    end
    if not s then
        s = Instance.new("Sky")
        s.Name = NO_SKY_NAME
        pcall(function()
            s.SkyboxBk, s.SkyboxDn, s.SkyboxFt = "", "", ""
            s.SkyboxLf, s.SkyboxRt, s.SkyboxUp = "", "", ""
            s.SunTextureId, s.MoonTextureId = "", ""
            s.StarCount = 0
            s.CelestialBodiesShown = false
        end)
        s.Parent = Lighting
    end
    -- 3) tắt ánh sáng môi trường để nền không ám xanh
    if skyEnv == nil then
        skyEnv = {
            d = Lighting.EnvironmentDiffuseScale,
            s = Lighting.EnvironmentSpecularScale,
        }
    end
    pcall(function()
        Lighting.EnvironmentDiffuseScale = 0
        Lighting.EnvironmentSpecularScale = 0
    end)
end

function SkyKill.restore()
    local s = Lighting:FindFirstChild(NO_SKY_NAME)
    if s then pcall(function() s:Destroy() end) end
    if skyOrig then
        pcall(function() skyOrig.Parent = Lighting end)
    end
    skyStore, skyOrig = nil, nil
    if skyEnv then
        pcall(function()
            Lighting.EnvironmentDiffuseScale = skyEnv.d
            Lighting.EnvironmentSpecularScale = skyEnv.s
        end)
        skyEnv = nil
    end
end

function SkyKill.sync()
    if S.skyOff then
        pcall(SkyKill.apply)
        status("Đã xóa bầu trời (chỉ máy bạn)")
    else
        pcall(SkyKill.restore)
        status("Đã trả bầu trời về gốc")
    end
end

function SkyKill.tick()
    if not S.skyOff then return end
    local now = clock()
    if now - skyLast < 1 then return end
    skyLast = now
    pcall(SkyKill.apply)
end

--==================================================================

--==================================================================
-- M4d · XÓA FULL MAP + XUYÊN TƯỜNG   (chỉ máy bạn thấy)
--   · Xóa map  = ẩn toàn bộ địa hình (giữ va chạm -> vẫn đứng trên nền)
--   · Xuyên tường = bỏ va chạm nhân vật + tự bám nền để không rơi xuống vực
--==================================================================
local MapX = {}
local mapHidden = setmetatable({}, { __mode = "k" })
local mapScanning = false
local mapLast = 0
local nocLast = 0

local function keepSet()
    local keep = {}
    local ok, list = pcall(function() return Players:GetPlayers() end)
    local plist = (ok and type(list) == "table") and list or {}
    local my = LP.Character
    if my then plist = plist end
    for _, pl in ipairs(plist) do
        local ch = pl.Character
        if ch then
            local okd, ds = pcall(function() return ch:GetDescendants() end)
            if okd and type(ds) == "table" then
                for _, q in ipairs(ds) do
                    if q:IsA("BasePart") then keep[q] = true end
                end
            end
            local rt = ch:FindFirstChild("HumanoidRootPart")
            if rt then keep[rt] = true end
        end
    end
    if my then
        local okd, ds = pcall(function() return my:GetDescendants() end)
        if okd and type(ds) == "table" then
            for _, q in ipairs(ds) do
                if q:IsA("BasePart") then keep[q] = true end
            end
        end
    end
    return keep
end

function MapX.hideAll()
    if mapScanning then return end
    mapScanning = true
    task.spawn(function()
        local keep = keepSet()
        local ok, list = pcall(function() return Workspace:GetDescendants() end)
        if ok and type(list) == "table" then
            local n, t0 = 0, clock()
            for i = 1, #list do
                local d = list[i]
                local skipX = false
                local xf = Workspace:FindFirstChild("ZAKA_XmasTrees")
                if d ~= nil and xf then pcall(function() skipX = d:IsDescendantOf(xf) end) end
                if d ~= nil and d:IsA("BasePart") and not keep[d] and not skipX then
                    local st = mapHidden[d]
                    if st == nil then
                        local ot, oc = 0, true
                        pcall(function() ot, oc = d.Transparency, d.CanCollide end)
                        mapHidden[d] = { t = ot, c = oc }
                        pcall(function() d.Transparency = 1 end)
                        n = n + 1
                    else
                        pcall(function() if d.Transparency < 1 then d.Transparency = 1 end end)
                    end
                end
                if clock() - t0 > 0.012 then
                    t0 = clock()
                    task.wait()
                end
            end
            if n > 0 then status("Đã xóa map: " .. n .. " mảnh") end
        end
        mapScanning = false
    end)
end

function MapX.restore()
    local n = 0
    for d, st in pairs(mapHidden) do
        if d ~= nil and d.Parent ~= nil then
            pcall(function()
                d.Transparency = st.t
                d.CanCollide = st.c
            end)
            n = n + 1
        end
        mapHidden[d] = nil
    end
    mapScanning = false
    status("Đã hiện lại map (" .. n .. " mảnh)")
end

function MapX.noclipTick()
    if not S.noclip then return end
    local now = clock()
    if now - nocLast < 0.12 then return end
    nocLast = now
    local ch = LP.Character
    if not ch then return end
    local hum = ch:FindFirstChildOfClass("Humanoid")
    local hrp = ch:FindFirstChild("HumanoidRootPart")
    if not (hum and hrp) then return end
    local okd, ds = pcall(function() return ch:GetDescendants() end)
    if okd and type(ds) == "table" then
        for _, q in ipairs(ds) do
            if q:IsA("BasePart") and q.CanCollide then
                pcall(function() q.CanCollide = false end)
            end
        end
    end
    -- tự bám nền: không có va chạm thì khỏi rơi xuống vực
    local okp, hit = pcall(function()
        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        params.FilterDescendantsInstances = { ch }
        return Workspace:Raycast(hrp.Position + Vector3.new(0, 6, 0), Vector3.new(0, -160, 0), params)
    end)
    if okp and hit and hit.Position then
        local hip = tonumber(hum.HipHeight) or 2
        local gy = hit.Position.Y + hip + 0.3
        if hrp.Position.Y < gy - 1 then
            local v = hrp.AssemblyLinearVelocity
            pcall(function() hrp.AssemblyLinearVelocity = Vector3.new(v.X, 0, v.Z) end)
            pcall(function()
                hrp.CFrame = CFrame.new(Vector3.new(hrp.Position.X, gy, hrp.Position.Z))
            end)
        end
    end
end

function MapX.tick()
    if S.mapKill then
        local now = clock()
        if now - mapLast > 2 then
            mapLast = now
            pcall(MapX.hideAll)
        end
    end
    pcall(MapX.noclipTick)
end


--==================================================================
-- M4e · CÂY THÔNG NOEL  (trồng quanh bạn · chỉ máy bạn thấy)
--   · nón lá xanh nhiều lớp + thân gỗ + sao vàng + đèn nháy đổi màu
--   · chỉ là part tạo ở client -> người khác không thấy
--==================================================================
local Xmas = {}
local XMAS_NAME = "ZAKA_XmasTrees"
local xmasCenter = nil
local xmasLast = 0
local xmasLights = {}
local XMAS_COUNT = 6
local LIGHT_COLORS = {
    Color3.fromRGB(255, 82, 82), Color3.fromRGB(255, 214, 64),
    Color3.fromRGB(80, 220, 255), Color3.fromRGB(120, 255, 140),
    Color3.fromRGB(255, 140, 255), Color3.fromRGB(255, 255, 255),
}

local function xmasFolder(makeIt)
    local f = Workspace:FindFirstChild(XMAS_NAME)
    if not f and makeIt then
        f = Instance.new("Folder")
        f.Name = XMAS_NAME
        f.Parent = Workspace
    end
    return f
end

local function rootPos()
    local ch = LP.Character
    if not ch then return nil end
    local hrp = ch:FindFirstChild("HumanoidRootPart")
    if hrp then return hrp.Position end
    return nil
end

local function groundAt(x, z)
    local ok, y = pcall(function()
        local filt = {}
        local ch = LP.Character
        if ch then filt[#filt + 1] = ch end
        local f = Workspace:FindFirstChild(XMAS_NAME)
        if f then filt[#filt + 1] = f end
        local ps = RaycastParams.new()
        local eFT = Enum.RaycastFilterType
        local okE, ex = pcall(function() return eFT.Exclude end)
        ps.FilterType = (okE and ex) and ex or eFT.Blacklist
        ps.FilterDescendantsInstances = filt
        pcall(function() ps.IgnoreWater = true end)
        local hit = Workspace:Raycast(Vector3.new(x, 600, z), Vector3.new(0, -1400, 0), ps)
        if hit then return hit.Position.Y end
        return nil
    end)
    if ok and y then return y end
    local p = rootPos()
    return p and (p.Y - 3) or 0
end

local function newPart(parent, name)
    local p = Instance.new("Part")
    p.Name = name or "XmasPart"
    p.Anchored = true
    p.CanCollide = false
    p.CastShadow = false
    pcall(function() p.CanTouch = false end)
    pcall(function() p.CanQuery = false end)
    p.TopSurface = Enum.SurfaceType.Smooth
    p.BottomSurface = Enum.SurfaceType.Smooth
    p.Parent = parent
    return p
end

-- đĩa tròn nằm ngang (cylinder xoay 90 độ)
local function disc(parent, cf, height, dia, color, mat)
    local p = newPart(parent, "XmasDisc")
    p.Material = mat or Enum.Material.SmoothPlastic
    p.Color = color
    p.Size = Vector3.new(height, dia, dia)
    pcall(function() p.Shape = Enum.PartType.Cylinder end)
    p.CFrame = cf * CFrame.Angles(0, 0, math.rad(90))
    return p
end

local function buildTree(folder, baseCF, scale)
    local model = Instance.new("Model")
    model.Name = "CayThongNoel"
    model.Parent = folder

    local H = 15 * scale
    local R = 5.4 * scale
    local trunkH = 3.2 * scale
    local bodyH = H - trunkH

    -- thân cây
    disc(model, baseCF * CFrame.new(0, trunkH / 2, 0), trunkH, 1.6 * scale,
        Color3.fromRGB(96, 62, 34), Enum.Material.Wood)

    -- tán: 10 lớp xếp chồng, bán kính giảm dần -> hình nón
    local layers = 10
    local dh = (bodyH / layers) * 1.5
    for i = 0, layers - 1 do
        local t = i / layers
        local r = R * (1 - t * 0.93)
        local y = trunkH + (i + 0.6) * (bodyH / layers)
        local col = (i % 2 == 0) and Color3.fromRGB(26, 122, 58) or Color3.fromRGB(20, 100, 46)
        disc(model, baseCF * CFrame.new(0, y, 0), dh, math.max(0.7, r * 2), col,
            Enum.Material.SmoothPlastic)
    end

    -- sao vàng trên đỉnh
    local top = trunkH + bodyH + 0.6 * scale
    local star = newPart(model, "XmasStar")
    star.Material = Enum.Material.Neon
    star.Color = Color3.fromRGB(255, 226, 96)
    star.Size = Vector3.new(1.5, 1.5, 1.5) * scale
    pcall(function() star.Shape = Enum.PartType.Ball end)
    star.CFrame = baseCF * CFrame.new(0, top, 0)
    local gl = Instance.new("PointLight")
    gl.Color = Color3.fromRGB(255, 226, 120)
    gl.Brightness = 2
    gl.Range = 16 * scale
    gl.Parent = star

    -- dây đèn nháy xoắn quanh cây
    for i = 1, 12 do
        local t = (i - 1) / 12
        local y = trunkH + 0.8 + t * (bodyH * 0.86)
        local rr = R * (1 - t * 0.84) + 0.4 * scale
        local ang = t * math.pi * 4.4
        local b = newPart(model, "XmasLight")
        b.Material = Enum.Material.Neon
        b.Color = LIGHT_COLORS[(i - 1) % #LIGHT_COLORS + 1]
        b.Size = Vector3.new(0.75, 0.75, 0.75) * scale
        pcall(function() b.Shape = Enum.PartType.Ball end)
        b.CFrame = baseCF * CFrame.new(math.cos(ang) * rr, y, math.sin(ang) * rr)
        pcall(function() b:SetAttribute("ph", i % #LIGHT_COLORS) end)
        xmasLights[#xmasLights + 1] = b
    end
    return model
end

local blinkOn = false
local function startBlink()
    if blinkOn then return end
    blinkOn = true
    task.spawn(function()
        local i = 0
        while true do
            task.wait(0.35)
            i = i + 1
            for k = #xmasLights, 1, -1 do
                local d = xmasLights[k]
                if d and d.Parent then
                    local ph = 0
                    pcall(function() ph = d:GetAttribute("ph") or 0 end)
                    pcall(function() d.Color = LIGHT_COLORS[(i + ph) % #LIGHT_COLORS + 1] end)
                else
                    table.remove(xmasLights, k)
                end
            end
        end
    end)
end

function Xmas.clear()
    xmasLights = {}
    xmasCenter = nil
    local f = Workspace:FindFirstChild(XMAS_NAME)
    if f then pcall(function() f:Destroy() end) end
end

function Xmas.build()
    pcall(Xmas.clear)
    local p = rootPos()
    if not p then return end
    local folder = xmasFolder(true)
    if not folder then return end
    xmasCenter = Vector3.new(p.X, p.Y, p.Z)
    local made = 0
    for i = 1, XMAS_COUNT do
        local ang = (i / XMAS_COUNT) * math.pi * 2 + 0.25
        local dist = 26 + ((i * 7) % 3) * 9
        local x = p.X + math.cos(ang) * dist
        local z = p.Z + math.sin(ang) * dist
        local y = groundAt(x, z)
        local scale = 0.85 + ((i * 3) % 4) * 0.1
        local ok = pcall(buildTree, folder, CFrame.new(x, y, z) * CFrame.Angles(0, ang, 0), scale)
        if ok then made = made + 1 end
    end
    startBlink()
    if made > 0 then status("Đã trồng " .. made .. " cây thông Noel quanh bạn") end
end

function Xmas.sync()
    if S.xmasTree then
        pcall(Xmas.build)
    else
        pcall(Xmas.clear)
        status("Đã dẹp cây thông Noel")
    end
end

function Xmas.tick()
    if not S.xmasTree then return end
    local now = clock()
    if now - xmasLast < 2 then return end
    xmasLast = now
    local f = xmasFolder(false)
    local p = rootPos()
    if not f then
        pcall(Xmas.build)
        return
    end
    if p and xmasCenter then
        local d = (Vector3.new(p.X, p.Y, p.Z) - xmasCenter).Magnitude
        if d > 150 then pcall(Xmas.build) end
    end
end

function Lag.tick()
    if S.lagCement then pcall(Lag.cementTick) end
end

--==================================================================
-- M4d · TUYẾT PHỦ MẶT ĐẤT  (v3.0 · Giáng sinh · chỉ máy bạn thấy)
--   Quét part quanh nhân vật -> màu trắng ngà + vật liệu Snow.
--   Lưu màu / vật liệu gốc -> tắt là trả lại y như cũ (không phá map).
--   Quét chia theo từng khung hình (~12ms/khung) nên không giật máy.
--==================================================================
local SnowG = {}
local SG = {
    on = false, saved = {}, scanning = false,
    lastTick = 0, radius = 780, maxParts = 1600,
    color = Color3.fromRGB(238, 245, 255),
}
local SNOW_MAT = nil
pcall(function() SNOW_MAT = Enum.Material.Snow end)
local SG_SKIP_MAT = { Water = true, Neon = true, Glass = true, ForceField = true }

local function matLeaf(m)
    local t = tostring(m)
    local i = t:find("Material.", 1, true)
    if i then return t:sub(i + 9) end
    if t:sub(1, 5) == "Enum." then return t:sub(6) end
    return t
end

local function sgZakaOwned(d)
    local q, n = d, 0
    while q and n < 10 do
        local nm = nil
        pcall(function() nm = q.Name end)
        if nm and (nm:sub(1, 4) == "ZAKA" or nm:sub(1, 4) == "Zaka") then return true end
        q = q.Parent
        n = n + 1
    end
    return false
end

local function sgChars()
    local t = {}
    local ok, pls = pcall(function() return Players:GetPlayers() end)
    if ok and type(pls) == "table" then
        for i = 1, #pls do
            local c = nil
            pcall(function() c = pls[i].Character end)
            if c then t[c] = true end
        end
    end
    local me = nil
    pcall(function() me = LP.Character end)
    if me then t[me] = true end
    return t
end

local sgCharsCache, sgCharsAt = nil, 0
local function sgCharsFast()
    local now = clock()
    if sgCharsCache and (now - sgCharsAt) < 1.0 then return sgCharsCache end
    sgCharsCache, sgCharsAt = sgChars(), now
    return sgCharsCache
end

local function sgUnder(d, set)
    local q, n = d, 0
    while q and n < 12 do
        if set[q] then return true end
        q = q.Parent
        n = n + 1
    end
    return false
end

local function sgOrigin()
    local ok, pos = pcall(function()
        local ch = LP.Character
        if not ch then return nil end
        local hrp = ch:FindFirstChild("HumanoidRootPart")
        return hrp and hrp.Position or nil
    end)
    if ok and pos then return pos end
    return Vector3.new(0, 0, 0)
end

-- part này có nên phủ tuyết không
local function sgCanSnow(d, chars)
    if not d then return false end
    local okI, isPart = pcall(function() return d:IsA("BasePart") end)
    if not (okI and isPart) then return false end
    if sgUnder(d, chars) then return false end
    if sgZakaOwned(d) then return false end
    local okm, m = pcall(function() return d.Material end)
    if okm and m then
        if SG_SKIP_MAT[matLeaf(m)] then return false end
        if SNOW_MAT then
            local oke, isSnow = pcall(function() return m == SNOW_MAT end)
            if oke and isSnow then return false end
        end
    end
    local okt, tr = pcall(function() return d.Transparency end)
    if okt and tr and tr >= 0.7 then return false end
    -- chỉ phủ mặt nằm ngang (đất, đường, nóc nhà) - bỏ tường dựng đứng
    local okc, up = pcall(function() return d.CFrame.UpVector end)
    if okc and up and up.Y ~= nil then
        if math.abs(up.Y) < 0.5 then return false end
    end
    -- bỏ part quá bé (hạt cát, lá cỏ vụn) cho nhẹ máy
    local oks, sz = pcall(function() return d.Size end)
    if oks and sz and sz.Magnitude and sz.Magnitude < 1.6 then return false end
    -- không phủ lên người / NPC
    local okt2, isCharModel = pcall(function()
        local par = d.Parent
        if not par then return false end
        return par:FindFirstChildOfClass("Humanoid") ~= nil
    end)
    if okt2 and isCharModel then return false end
    return true
end

local function sgApplyPart(d)
    local st = {}
    pcall(function() st.mat = d.Material end)
    pcall(function() st.col = d.Color end)
    pcall(function() st.refl = d.Reflectance end)
    SG.saved[d] = st
    if SNOW_MAT then pcall(function() d.Material = SNOW_MAT end) end
    pcall(function() d.Color = SG.color end)
    pcall(function() if d.Reflectance > 0.06 then d.Reflectance = 0.02 end end)
end

function SnowG.restore()
    local n = 0
    for d, st in pairs(SG.saved) do
        if d ~= nil and d.Parent ~= nil and st then
            if st.mat ~= nil then pcall(function() d.Material = st.mat end) end
            if st.col ~= nil then pcall(function() d.Color = st.col end) end
            if st.refl ~= nil then pcall(function() d.Reflectance = st.refl end) end
            n = n + 1
        end
        SG.saved[d] = nil
    end
    SG.on = false
    SG.scanning = false
    return n
end

function SnowG.apply()
    if SG.scanning then return end
    SG.on = true
    SG.scanning = true
    task.spawn(function()
        local origin = sgOrigin()
        local chars = sgChars()
        local ok, list = pcall(function() return Workspace:GetDescendants() end)
        local cand = {}
        if ok and type(list) == "table" then
            local t0 = clock()
            for i = 1, #list do
                local d = list[i]
                if d and not SG.saved[d] then
                    local okp, pos = pcall(function() return d.Position end)
                    if okp and pos then
                        local dx, dz = pos.X - origin.X, pos.Z - origin.Z
                        local dist = math.sqrt(dx * dx + dz * dz)
                        if dist <= SG.radius and math.abs(pos.Y - origin.Y) <= 300 then
                            if sgCanSnow(d, chars) then
                                cand[#cand + 1] = { d = d, k = dist }
                            end
                        end
                    end
                end
                if clock() - t0 > 0.012 then
                    t0 = clock()
                    task.wait()
                end
            end
        end
        table.sort(cand, function(a, b) return a.k < b.k end)
        local n, t1 = 0, clock()
        for i = 1, #cand do
            if not SG.on then break end
            if n >= SG.maxParts then break end
            local d = cand[i].d
            if d and d.Parent then
                pcall(sgApplyPart, d)
                n = n + 1
            end
            if clock() - t1 > 0.014 then
                t1 = clock()
                task.wait()
            end
        end
        SG.scanning = false
        if SG.on and n > 0 then status("Đã phủ tuyết mặt đất: " .. n .. " mảnh đất") end
    end)
end

function SnowG.applyOne(d)
    if not SG.on or not d or SG.saved[d] then return end
    if sgCanSnow(d, sgCharsFast()) then pcall(sgApplyPart, d) end
end

function SnowG.tick()
    if not SG.on then return end
    local now = clock()
    if now - SG.lastTick < 5 then return end
    SG.lastTick = now
    if SG.scanning then return end
    -- map mới load khi đi sang chỗ khác -> phủ thêm quanh nhân vật
    local origin = sgOrigin()
    local chars = sgChars()
    local ok, parts = pcall(function() return Workspace:GetPartBoundsInRadius(origin, 220) end)
    if not (ok and type(parts) == "table") then return end
    local n = 0
    for i = 1, #parts do
        local d = parts[i]
        if d and not SG.saved[d] then
            local okp, pos = pcall(function() return d.Position end)
            if okp and pos and math.abs(pos.Y - origin.Y) <= 260 and sgCanSnow(d, chars) then
                pcall(sgApplyPart, d)
                n = n + 1
                if n >= 400 then break end
            end
        end
    end
    if n > 0 then status("Tuyết phủ thêm: " .. n .. " mảnh đất") end
end

function SnowG.sync()
    if S.shaderSnowGround then
        if not SG.on then
            task.spawn(function() pcall(SnowG.apply) end)
        end
    else
        local n = SnowG.restore()
        if n > 0 then status("Đã cho tuyết tan (" .. n .. " mảnh)") end
    end
end

Workspace.DescendantAdded:Connect(function(d)
    if not d then return end
    if (S.lagAura or S.lagSlash or S.lagSmoke) and LAG_PARTICLE[d.ClassName] then
        pcall(killFx, d)
    end
    if S.lagCement and d:IsA("BasePart") then pcall(grayize, d) end
    if S.shaderSnowGround and d:IsA("BasePart") then pcall(SnowG.applyOne, d) end
end)

--==================================================================
-- M4b · AIM CHIÊU  (tự xoay mặt về mục tiêu -> chiêu trúng)
--==================================================================
local Aim = {}
local AIM_UI = {}
local AIM = {
    on = false, range = 350, mode = "near",
    pin = false, players = false, smooth = true,
}

local aimPick, aimPinned, aimScanAt, aimInfo = nil, nil, -1e9, "--"

local function charRoot()
    local c = LP.Character
    return c and c:FindFirstChild("HumanoidRootPart") or nil
end

local function targetOf(m)
    if not m or not m.Parent then return nil end
    local hum = m:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return nil end
    local root = m:FindFirstChild("HumanoidRootPart") or m.PrimaryPart or m:FindFirstChild("Head")
    if not root then return nil end
    return root, hum
end

local function collect(lpRoot)
    local out = {}
    local function add(m, isPlayer)
        if not m or m == LP.Character then return end
        if not isPlayer and Players:GetPlayerFromCharacter(m) then return end
        local root, hum = targetOf(m)
        if not root then return end
        local d = (root.Position - lpRoot.Position).Magnitude
        if d > AIM.range then return end
        out[#out + 1] = { model = m, root = root, hum = hum, dist = d }
    end
    local folder = Workspace:FindFirstChild("Enemies")
    if folder then
        for _, m in ipairs(folder:GetChildren()) do add(m, false) end
    end
    if #out == 0 then
        for _, m in ipairs(Workspace:GetChildren()) do
            if m:IsA("Model") then add(m, false) end
        end
    end
    if AIM.players then
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= LP then add(p.Character, true) end
        end
    end
    return out
end

function Aim.scan()
    local lpRoot = charRoot()
    if not lpRoot then return nil end
    local list = collect(lpRoot)
    if #list == 0 then return nil end
    local best = list[1]
    if AIM.mode == "hp" then
        for _, t in ipairs(list) do
            if t.hum.Health < best.hum.Health then best = t end
        end
    elseif AIM.mode == "crowd" then
        local bestN = -1
        for _, t in ipairs(list) do
            local n = 0
            for _, o in ipairs(list) do
                if o ~= t and (o.root.Position - t.root.Position).Magnitude < 45 then
                    n = n + 1
                end
            end
            if n > bestN then best, bestN = t, n end
        end
    else
        for _, t in ipairs(list) do
            if t.dist < best.dist then best = t end
        end
    end
    return best
end

function Aim.reset()
    aimPick, aimPinned, aimInfo = nil, nil, "--"
    aimScanAt = -1e9
end

function Aim.info() return aimInfo end

function Aim.tick()
    if not AIM.on then return end
    local lpRoot = charRoot()
    if not lpRoot then Aim.reset() return end

    local now = clock()

    if AIM.pin and aimPinned then
        local r, hum = targetOf(aimPinned)
        if r and hum and (r.Position - lpRoot.Position).Magnitude <= AIM.range then
            aimPick = { model = aimPinned, root = r, hum = hum }
        else
            aimPinned, aimPick = nil, nil
        end
    end

    -- đổi mục tiêu định kỳ (0.35s) để bám con gần nhất / HP thấp nhất
    -- ghim thì chỉ đổi khi mục tiêu chết hoặc ra khỏi phạm vi
    local due = (not AIM.pin) and (now - aimScanAt > 0.35)
    if (not aimPick or due) and not (AIM.pin and aimPinned) then
        aimScanAt = now
        local pick = Aim.scan()
        if pick then
            aimPick = pick
            if AIM.pin then aimPinned = pick.model end
        elseif not AIM.pin then
            aimPick = nil
        end
    end

    local t = aimPick
    if not t or not t.root or not t.root.Parent then return end
    local tp, pp = t.root.Position, lpRoot.Position
    local flat = Vector3.new(tp.X, pp.Y, tp.Z)
    local gap = (flat - pp).Magnitude
    if gap < 0.6 then return end

    local want = CFrame.lookAt(pp, flat)
    if AIM.smooth then
        lpRoot.CFrame = lpRoot.CFrame:Lerp(want, 0.35)
    else
        lpRoot.CFrame = want
    end
    aimInfo = string.format("%s · %d studs", string.sub(t.model.Name, 1, 16), math.floor(gap))
end

--==================================================================
-- M5 · GUI
--==================================================================
local C = {
    bg     = Color3.fromRGB(10, 10, 20),
    panel  = Color3.fromRGB(16, 16, 38),
    card   = Color3.fromRGB(20, 18, 46),
    line   = Color3.fromRGB(124, 58, 237),
    txt    = Color3.fromRGB(245, 243, 255),
    dim    = Color3.fromRGB(174, 168, 214),
    acc    = Color3.fromRGB(168, 85, 247),
    acc2   = Color3.fromRGB(59, 130, 246),
    ok     = Color3.fromRGB(74, 222, 128),
    bad    = Color3.fromRGB(248, 113, 113),
    off    = Color3.fromRGB(46, 42, 84),
    -- // tông công tắc kiểu ảnh: rãnh xám đậm + núm trắng + sáng xanh khi bật
    rowBg   = Color3.fromRGB(20, 19, 27),
    trkOff  = Color3.fromRGB(43, 43, 51),
    trkOn1  = Color3.fromRGB(34, 211, 238),
    trkOn2  = Color3.fromRGB(52, 211, 153),
    glowGrn = Color3.fromRGB(74, 222, 128),
}

local GUI, TOGGLES = {}, {}

local function corner(p, r)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, r or 10)
    c.Parent = p
    return c
end
local function stroke(p, col, a, th)
    local s = Instance.new("UIStroke")
    s.Color = col or C.line
    s.Thickness = th or 1
    s.Transparency = a or 0.2
    s.Parent = p
    return s
end
local function grad(p, c1, c2)
    local g = Instance.new("UIGradient")
    g.Color = ColorSequence.new(c1, c2)
    g.Rotation = 45
    g.Parent = p
    return g
end
local function drag(frame, handle)
    local dragging, sp, si = false, nil, nil
    handle.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch then
            dragging, si, sp = true, i.Position, frame.Position
        end
    end)
    UIS.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement
            or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - si
            frame.Position = UDim2.new(sp.X.Scale, sp.X.Offset + d.X,
                                       sp.Y.Scale, sp.Y.Offset + d.Y)
        end
    end)
    UIS.InputEnded:Connect(function()
        dragging = false
    end)
end
local function section(parent, text, order)
    local h = Instance.new("TextLabel")
    h.Size = UDim2.new(1, -6, 0, 15)
    h.BackgroundTransparency = 1
    h.Text = string.upper(text)
    h.Font = Enum.Font.GothamBlack
    h.TextSize = 11
    h.TextStrokeTransparency = 0.6
    h.TextStrokeColor3 = Color3.fromRGB(168, 85, 247)
    h.TextColor3 = C.dim
    h.TextXAlignment = Enum.TextXAlignment.Left
    h.LayoutOrder = order
    h.Parent = parent
    return h
end

local function makeToggle(parent, key, text, sub, getter, setter, order)
    local row = Instance.new("TextButton")
    row.Size = UDim2.new(1, -8, 0, 54)
    row.BackgroundColor3 = C.rowBg
    row.BackgroundTransparency = 0.12
    row.BorderSizePixel = 0
    row.Text = ""
    row.AutoButtonColor = false
    row.LayoutOrder = order
    row.Parent = parent
    corner(row, 8)
    stroke(row, Color3.fromRGB(255, 255, 255), 0.94, 1)

    local lb = Instance.new("TextLabel")
    lb.Size = UDim2.new(1, -74, 0, 15)
    lb.Position = UDim2.new(0, 12, 0, sub and 7 or 19)
    lb.BackgroundTransparency = 1
    lb.Text = text
    lb.Font = Enum.Font.GothamBold
    lb.TextSize = 14
    lb.TextXAlignment = Enum.TextXAlignment.Left
    lb.TextColor3 = C.txt
    lb.Parent = row

    if sub then
        local sb = Instance.new("TextLabel")
        sb.Size = UDim2.new(1, -74, 0, 11)
        sb.Position = UDim2.new(0, 12, 0, 27)
        sb.BackgroundTransparency = 1
        sb.RichText = true
        sb.Text = "<i>" .. sub .. "</i>"
        sb.Font = Enum.Font.Gotham
        sb.TextSize = 11
        sb.TextColor3 = C.dim
        sb.TextXAlignment = Enum.TextXAlignment.Left
        sb.TextTruncate = Enum.TextTruncate.AtEnd
        sb.Parent = row
        -- giữ text gốc để bộ lọc tìm kiếm vẫn khớp
        sb:SetAttribute("RawText", sub)
    end

    -- // ==== công tắc kiểu ảnh: rãnh thuốc xám đậm + núm trắng tròn ====
    local TW, TH, KS, PAD = 46, 26, 20, 3

    local track = Instance.new("Frame")
    track.Size = UDim2.fromOffset(TW, TH)
    track.Position = UDim2.new(1, -(TW + 10), 0.5, -TH / 2)
    track.BackgroundColor3 = getter() and C.trkOn2 or C.trkOff
    track.BorderSizePixel = 0
    track.Parent = row
    corner(track, 99)

    local trackGrad = Instance.new("UIGradient")
    trackGrad.Color = (getter() and ColorSequence.new(C.trkOn1, C.trkOn2))
        or ColorSequence.new(C.trkOff, C.trkOff)
    trackGrad.Rotation = 0
    trackGrad.Parent = track

    local trackGlow = Instance.new("UIStroke")
    trackGlow.Color = getter() and C.glowGrn or Color3.fromRGB(255, 255, 255)
    trackGlow.Thickness = getter() and 2 or 1
    trackGlow.Transparency = getter() and 0.15 or 0.94
    trackGlow.Parent = track

    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(KS, KS)
    knob.Position = getter()
        and UDim2.new(1, -(KS + PAD), 0.5, -KS / 2)
        or  UDim2.new(0, PAD, 0.5, -KS / 2)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.ZIndex = 3
    knob.Parent = track
    corner(knob, 99)

    -- bóng mờ quanh núm cho nổi khối như ảnh
    local knobStroke = Instance.new("UIStroke")
    knobStroke.Color = Color3.fromRGB(0, 0, 0)
    knobStroke.Thickness = 1.5
    knobStroke.Transparency = 0.82
    knobStroke.Parent = knob

    TOGGLES[key] = {
        track = track, knob = knob, grad = trackGrad, glow = trackGlow,
        getter = getter, tw = TW, th = TH, k = KS, pad = PAD,
    }

    row.MouseButton1Click:Connect(function()
        local nv = not getter()
        setter(nv)
        GUI.paint(key)
        status((nv and "BẬT · " or "TẮT · ") .. text)
    end)
    return row
end

function GUI.paint(key)
    local t = TOGGLES[key]
    if not t then return end
    local on = t.getter()
    local info = TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

    TweenService:Create(t.track, info, {
        BackgroundColor3 = on and C.trkOn2 or C.trkOff,
    }):Play()

    TweenService:Create(t.knob, info, {
        Position = on
            and UDim2.new(1, -((t.k or 20) + (t.pad or 3)), 0.5, -((t.k or 20) / 2))
            or  UDim2.new(0, t.pad or 3, 0.5, -((t.k or 20) / 2)),
    }):Play()

    if t.grad then
        t.grad.Color = on and ColorSequence.new(C.trkOn1, C.trkOn2)
            or ColorSequence.new(C.trkOff, C.trkOff)
    end

    if t.glow then
        t.glow.Color = on and C.glowGrn or Color3.fromRGB(255, 255, 255)
        t.glow.Thickness = on and 2 or 1
        TweenService:Create(t.glow, info, {
            Transparency = on and 0.15 or 0.94,
        }):Play()
    end
end

local function miniRow(parent, labels, onClick, order, size)
    local wrap = Instance.new("Frame")
    wrap.Size = UDim2.new(1, -8, 0, 36)
    wrap.BackgroundTransparency = 1
    wrap.LayoutOrder = order
    wrap.Parent = parent

    local lay = Instance.new("UIListLayout")
    lay.FillDirection = Enum.FillDirection.Horizontal
    lay.Padding = UDim.new(0, 4)
    lay.SortOrder = Enum.SortOrder.LayoutOrder
    lay.Parent = wrap

    for i, label in ipairs(labels) do
        local b = Instance.new("TextButton")
        b.Size = UDim2.new(1 / #labels, -4, 1, 0)
        b.BackgroundColor3 = C.card
        b.BackgroundTransparency = 0.22
        b.Text = label
        b.Font = Enum.Font.GothamBlack
        b.TextSize = size or 12
        b.TextColor3 = C.txt
        b.BorderSizePixel = 0
        b.AutoButtonColor = false
        b.LayoutOrder = i
        b.Parent = wrap
        corner(b, 8)
        stroke(b, C.line, 0.15)
        b.MouseButton1Click:Connect(function() onClick(i, label) end)
    end
    return wrap
end

--==================================================================
-- M5b · FONT  (ĐẬM NGHIÊNG như mẫu · đổi font menu + UI game)
--==================================================================
-- "italic" (mặc định) = ĐẬM + NGHIÊNG, kiểu 𝙏𝙧ầ𝙣 𝙏𝙞ế𝙣 𝘿𝙪𝙮 𝙎𝙀𝙊.
-- Roblox không có Enum.Font nghiêng -> dùng FontFace + Enum.FontStyle.Italic.
-- "mc" = Arcade (font khối) + nét dày; dán ID .ttf thì nó dùng đúng font đó.
local Fonts = {}

local FONT_FILE = "ZAKA_Font_v5.json"   -- đổi tên file -> bỏ cấu hình font nghiêng cũ trên máy
local FONT_ID   = ""     -- rbxassetid của .ttf đã upload (chỉ phần số)
local FONT_LAST = "default"   -- mặc định: GIỮ FONT GỐC từng dòng (dễ đọc, icon không bị ăn)

local BUILTIN = {
    bold    = { name = "Đậm", font = Enum.Font.GothamBlack },
    semi    = { name = "Đậm vừa", font = Enum.Font.GothamBold },
    code    = { name = "Code",      font = Enum.Font.Code },
    sci     = { name = "Sci-Fi",    font = Enum.Font.SciFi },
    gotham  = { name = "Gotham",    font = Enum.Font.Gotham },
    fantasy = { name = "Fantasy",   font = Enum.Font.Fantasy },
    oswald  = { name = "Oswald",    font = Enum.Font.Oswald },
    ttf     = { name = "Tải .ttf",  font = Enum.Font.GothamBold },
    michroma= { name = "Michroma",  font = Enum.Font.Michroma },
    default = { name = "Mặc định",  font = nil },
}

local origFont   = setmetatable({}, { __mode = "k" })
local origStroke = setmetatable({}, { __mode = "k" })
local origFace   = setmetatable({}, { __mode = "k" })   -- FontFace gốc (để "Gốc" trả lại đúng)

--==================================================================
-- CHỮ ĐẬM + NGHIÊNG
-- Roblox KHÔNG có Enum.Font nghiêng, chỉ có FontFace + FontStyle.Italic.
-- Nên chữ nghiêng phải dựng qua Font.new(family, weight, Italic).
--==================================================================
local FACE_CACHE = {}

local function weightOf(w)
    local W = Enum.FontWeight
    local ok, v = pcall(function() return W[w] end)
    if ok and v then return v end
    return W.Bold
end

local function italicFace(w)
    local key = tostring(w or "heavy")
    if FACE_CACHE[key] ~= nil then
        return FACE_CACHE[key] or nil
    end
    local weight = weightOf(({
        heavy = "Heavy", bold = "Bold", medium = "Medium",
    })[key] or "Heavy")

    local face = nil
    -- 1) family dựng sẵn của Roblox (có bộ nghiêng)
    for _, fam in ipairs({
        "rbxasset://fonts/families/GothamSSm.json",
        "rbxasset://fonts/families/Gotham.json",
        "rbxasset://fonts/families/SourceSansPro.json",
    }) do
        local ok, f = pcall(function()
            return Font.new(fam, weight, Enum.FontStyle.Italic)
        end)
        if ok and f then face = f break end
    end
    -- 2) API mới: Font.fromName
    if not face then
        local ok, f = pcall(function()
            return Font.fromName("Gotham", weight, Enum.FontStyle.Italic)
        end)
        if ok and f then face = f end
    end

    FACE_CACHE[key] = face or false
    return face
end


local function isTextObj(o)
    return o:IsA("TextLabel") or o:IsA("TextButton") or o:IsA("TextBox")
end

-- duyệt cây bằng GetChildren (an toàn với mọi executor) + ngân sách thời gian
local function eachDesc(root, fn, budget)
    if not root then return 0 end
    local t0, n = os.clock(), 0
    local stack = { root }
    while #stack > 0 do
        local o = table.remove(stack)
        local ok, kids = pcall(function() return o:GetChildren() end)
        if ok and kids then
            for _, c in ipairs(kids) do stack[#stack + 1] = c end
        end
        if o ~= root then
            n = n + 1
            if fn and fn(o) == false then return n end
            if budget and os.clock() - t0 > budget then return n end
        end
    end
    return n
end

local function applyOne(o)
    if not isTextObj(o) then return end
    if origFont[o] == nil then
        pcall(function() origFont[o] = o.Font end)
        pcall(function() origStroke[o] = o.TextStrokeTransparency end)
        pcall(function() origFace[o] = o.FontFace end)
    end

    if FONT_LAST == "default" then
        local of = origFont[o]
        if of then pcall(function() o.Font = of end) end
        local ofc = origFace[o]
        if ofc then pcall(function() o.FontFace = ofc end) end
        local st = origStroke[o]
        if st then pcall(function() o.TextStrokeTransparency = st end) end
        return
    end

    -- 0) BẢO VỆ ICON (đặt lên ĐẦU): dòng nào có icon/emoji thì KHÔNG bao giờ ép font riêng,
    --    vì font riêng (nhất là FontFace nghiêng) làm icon thành ô vuông.
    local okTx, tx = pcall(function() return o.Text end)
    if okTx and type(tx) == "string"
        and (tx:find("[\240-\244]") or tx:find("[\226\128\147]") or tx:find("[\226\154\161]")
             or tx:find("[\226\153\187]") or tx:find("[\226\156\149]")) then
        local of = origFont[o]
        if of then pcall(function() o.Font = of end) end
        local ofc = origFace[o]
        if ofc then pcall(function() o.FontFace = ofc end) end
        return
    end

    -- 1) có ID font .ttf riêng -> dùng đúng font đó
    if FONT_LAST == "ttf" and FONT_ID ~= "" then
        local okf, f = pcall(function()
            return Font.new("rbxassetid://" .. FONT_ID,
                Enum.FontWeight.Regular, Enum.FontStyle.Normal)
        end)
        if okf and f then
            if pcall(function() o.FontFace = f end) then return end
        end
    end

    -- 2) font dựng sẵn
    local b = BUILTIN[FONT_LAST] or BUILTIN.gotham
    if b.font then
        pcall(function() o.Font = b.font end)
        pcall(function() o.FontFace = Font.fromEnum(b.font) end)
    end
end

local function playerGui()
    local ok, pg = pcall(function() return LP:FindFirstChild("PlayerGui") end)
    if ok then return pg end
    return nil
end

function Fonts.applyMenu()
    if not GUI.root then return end
    eachDesc(GUI.root, applyOne)
end

function Fonts.applyGame()
    local pg = playerGui()
    if not pg then return 0 end
    return eachDesc(pg, function(o)
        if isTextObj(o) then applyOne(o) end
    end, 0.012)
end

function Fonts.restoreGame()
    local pg = playerGui()
    if not pg then return end
    eachDesc(pg, function(o)
        if isTextObj(o) and origFont[o] then
            pcall(function() o.Font = origFont[o] end)
            local ofc = origFace[o]
            if ofc then pcall(function() o.FontFace = ofc end) end
        end
    end, 0.012)
end

local fontLoop = false
function Fonts.ensureLoop()
    if fontLoop then return end
    fontLoop = true
    task.spawn(function()
        while true do
            task.wait(3)
            if S.fontGame then pcall(Fonts.applyGame) end
        end
    end)
end

local function saveFont()
    pcall(function()
        writefile(FONT_FILE, game:GetService("HttpService"):JSONEncode({
            id = FONT_ID, name = FONT_LAST,
        }))
    end)
end

local function loadFont()
    local raw = readFileSafe(FONT_FILE)
    if not raw then return end
    local d = decode(raw)
    if type(d) ~= "table" then return end
    if type(d.id) == "string" then FONT_ID = d.id end
    if type(d.name) == "string" and BUILTIN[d.name] then
        FONT_LAST = d.name
        S.fontName = d.name
    end
end

function Fonts.set(key)
    if not BUILTIN[key] then key = "gotham" end
    FONT_LAST, S.fontName = key, key
    saveFont()
    Fonts.applyMenu()
    if S.fontGame then task.spawn(function() pcall(Fonts.applyGame) end) end
    status("Phông chữ: " .. BUILTIN[key].name)
end

-- dán ID: nhận "1234567890" hoặc cả "rbxassetid://1234567890"
function Fonts.setId(input)
    local s = tostring(input or ""):gsub("%s", "")
    local digits = s:match("(%d%d%d%d+)")
    if not digits then
        status("ID font không hợp lệ (chỉ cần dãy số)")
        return false
    end

    -- kiểm tra nhẹ: chỉ chặn khi Roblox báo FAIL hẳn (tránh chữ trắng xoá)
    local bad = false
    pcall(function()
        local CP = game:GetService("ContentProvider")
        local f = Font.new("rbxassetid://" .. digits,
            Enum.FontWeight.Regular, Enum.FontStyle.Normal)
        pcall(function() CP:PreloadAsync({ f }) end)
        local st = CP:GetAssetFetchStatus("rbxassetid://" .. digits)
        if st == Enum.AssetFetchStatus.Failure then bad = true end
    end)
    if bad then
        status("Font chưa tải được — kiểm tra ID / quyền sở hữu")
        return false
    end

    FONT_ID, FONT_LAST, S.fontName = digits, "mc", "mc"
    saveFont()
    Fonts.applyMenu()
    if S.fontGame then task.spawn(function() pcall(Fonts.applyGame) end) end
    status("Đã áp font .ttf ✔")
    return true
end

function Fonts.currentId() return FONT_ID end
function Fonts.currentName() return (BUILTIN[FONT_LAST] or BUILTIN.bold).name end

loadFont()

-- v2.9: dọn cấu hình font nghiêng đời cũ (v2.4 -> v2.8) để máy không tự nạp lại phông khó đọc
pcall(function() if delfile then delfile("ZAKA_Font_v4.json") end end)
pcall(function() if delfile then delfile("ZAKA_Font_v3.json") end end)
if FONT_LAST == "italic" or FONT_LAST == "ibold" or FONT_LAST == "italic2"
   or FONT_LAST == "mc" then
    FONT_LAST = "default"
end

--==================================================================
-- M5c · SHADER FULL HD  (hoàng hôn + mưa + nước phản chiếu như ảnh)
--==================================================================
local Shader = {}
local SH = {
    base = nil, water = nil, fx = {},
    rainGui = nil, drops = {}, rainOn = false,
    snowGui = nil, flakes = {}, snowOn = false,
    hdSaved = nil, lastTick = 0,
}

local function C3(r, g, b) return Color3.fromRGB(r, g, b) end

local PRESETS = {
    -- ⭐ preset "như ảnh": trời hoàng hôn đỏ-cam, mưa, mặt nước ánh vàng
    -- sáng rõ, ấm như ảnh nhưng KHÔNG chói: nâng sáng vừa, bloom ngưỡng cao, giảm tương phản gắt
    sunset = {
        clock = 17.15, brightness = 3.55,
        ambient = C3(134, 98, 90), outdoor = C3(255, 190, 152),
        shiftTop = C3(255, 200, 164), shiftBottom = C3(170, 110, 94),
        exposure = 0.26, envDiff = 1.0, envSpec = 1.0,
        fogColor = C3(255, 198, 166), fogStart = 760, fogEnd = 17000,
        ccBright = 0.015, ccContrast = 0.13, ccSat = 0.28, ccTint = C3(255, 210, 180),
        bloomI = 0.95, bloomS = 46, bloomT = 0.97,
        sunI = 0.14, sunS = 1.15,
        atmoD = 0.32, atmoO = 0.12, atmoC = C3(255, 186, 152),
        atmoDecay = C3(160, 88, 74), atmoGlare = 0.10, atmoHaze = 2.2,
        waterColor = C3(255, 172, 134), waterTrans = 0.07,
        waterRefl = 0.42, waterWave = 0.08,
    },
    -- ☀️ ban ngày trong xanh, nét căng
    day = {
        clock = 13.2, brightness = 3.0,
        ambient = C3(120, 130, 145), outdoor = C3(210, 225, 245),
        shiftTop = C3(235, 245, 255), shiftBottom = C3(120, 135, 150),
        exposure = 0.18, envDiff = 0.9, envSpec = 0.9,
        fogColor = C3(196, 214, 235), fogStart = 700, fogEnd = 20000,
        ccBright = 0.02, ccContrast = 0.18, ccSat = 0.22, ccTint = C3(238, 246, 255),
        bloomI = 0.9, bloomS = 28, bloomT = 0.94,
        sunI = 0.22, sunS = 0.9,
        atmoD = 0.30, atmoO = 0.10, atmoC = C3(200, 220, 245),
        atmoDecay = C3(110, 130, 155), atmoGlare = 0.1, atmoHaze = 1.2,
        waterColor = C3(90, 175, 210), waterTrans = 0.22,
        waterRefl = 0.30, waterWave = 0.14,
    },
    -- 🌙 đêm neon tím
    night = {
        clock = 0.4, brightness = 1.6,
        ambient = C3(52, 58, 96), outdoor = C3(64, 72, 128),
        shiftTop = C3(78, 88, 150), shiftBottom = C3(28, 30, 60),
        exposure = 0.35, envDiff = 0.8, envSpec = 0.9,
        fogColor = C3(46, 52, 92), fogStart = 300, fogEnd = 9000,
        ccBright = 0.02, ccContrast = 0.26, ccSat = 0.30, ccTint = C3(186, 196, 255),
        bloomI = 1.7, bloomS = 34, bloomT = 0.80,
        sunI = 0.06, sunS = 0.6,
        atmoD = 0.40, atmoO = 0.10, atmoC = C3(96, 108, 190),
        atmoDecay = C3(40, 44, 92), atmoGlare = 0.15, atmoHaze = 1.6,
        waterColor = C3(60, 70, 150), waterTrans = 0.16,
        waterRefl = 0.50, waterWave = 0.12,
    },
    -- 🌫️ sương mù điện ảnh
    fog = {
        clock = 8.4, brightness = 2.2,
        ambient = C3(150, 150, 156), outdoor = C3(206, 206, 210),
        shiftTop = C3(214, 216, 222), shiftBottom = C3(120, 122, 130),
        exposure = 0.20, envDiff = 0.8, envSpec = 0.7,
        fogColor = C3(206, 210, 218), fogStart = 30, fogEnd = 900,
        ccBright = 0.4, ccContrast = 0.05, ccSat = -0.35, ccTint = C3(215, 220, 230),
        bloomI = 0.7, bloomS = 40, bloomT = 0.95,
        sunI = 0.10, sunS = 0.8,
        atmoD = 0.62, atmoO = 0.0, atmoC = C3(214, 218, 226),
        atmoDecay = C3(150, 154, 162), atmoGlare = 0.05, atmoHaze = 8.0,
        waterColor = C3(150, 158, 170), waterTrans = 0.30,
        waterRefl = 0.25, waterWave = 0.05,
    },
    -- 🎄 GIÁNG SINH: trời mùa đông, cảnh vật sáng trắng lạnh, sương tuyết dày + tuyết rơi
    -- (không chói: sáng đều, tương phản thấp, bloom ngưỡng cao)
    xmas = {
        clock = 15.6, brightness = 2.85,
        ambient = C3(198, 214, 236), outdoor = C3(232, 242, 255),
        shiftTop = C3(242, 249, 255), shiftBottom = C3(176, 194, 218),
        exposure = 0.20, envDiff = 1.0, envSpec = 1.0,
        fogColor = C3(228, 240, 252), fogStart = 90, fogEnd = 3000,
        ccBright = 0.05, ccContrast = 0.07, ccSat = -0.14, ccTint = C3(226, 240, 255),
        bloomI = 0.68, bloomS = 42, bloomT = 0.96,
        sunI = 0.08, sunS = 0.9,
        atmoD = 0.50, atmoO = 0.0, atmoC = C3(236, 245, 255),
        atmoDecay = C3(182, 200, 224), atmoGlare = 0.04, atmoHaze = 4.6,
        waterColor = C3(168, 206, 232), waterTrans = 0.20,
        waterRefl = 0.34, waterWave = 0.05,
    },
}

local LIGHT_KEYS = {
    "ClockTime", "GlobalShadows", "Brightness", "Ambient", "OutdoorAmbient",
    "ColorShift_Top", "ColorShift_Bottom", "ExposureCompensation",
    "EnvironmentDiffuseScale", "EnvironmentSpecularScale",
    "FogColor", "FogStart", "FogEnd",
}
local WATER_KEYS = { "WaterColor", "WaterTransparency", "WaterReflectance", "WaterWaveSize" }

local function preset() return PRESETS[S.shaderPreset] or PRESETS.sunset end

local function terrainNow()
    local ok, t = pcall(function() return Workspace:FindFirstChildOfClass("Terrain") end)
    if ok then return t end
    return nil
end

function Shader.saveBase()
    if SH.base then return end
    local b = {}
    for i = 1, #LIGHT_KEYS do
        local k = LIGHT_KEYS[i]
        local ok, v = pcall(function() return Lighting[k] end)
        if ok and v ~= nil then b[k] = v end
    end
    SH.base = b
    local t = terrainNow()
    if t then
        local w = {}
        for i = 1, #WATER_KEYS do
            local k = WATER_KEYS[i]
            local ok, v = pcall(function() return t[k] end)
            if ok and v ~= nil then w[k] = v end
        end
        SH.water = { terr = t, vals = w }
    end
end

function Shader.applyBase()
    Shader.saveBase()
    local p = preset()
    pcall(function()
        Lighting.ClockTime = p.clock
        Lighting.Brightness = p.brightness
        Lighting.Ambient = p.ambient
        Lighting.OutdoorAmbient = p.outdoor
        Lighting.ColorShift_Top = p.shiftTop
        Lighting.ColorShift_Bottom = p.shiftBottom
        Lighting.ExposureCompensation = p.exposure
        Lighting.EnvironmentDiffuseScale = p.envDiff
        Lighting.EnvironmentSpecularScale = p.envSpec
        Lighting.FogColor = p.fogColor
        Lighting.FogStart = p.fogStart
        Lighting.FogEnd = p.fogEnd
    end)
    if S.shaderSnowMap then
        pcall(function()
            Lighting.Brightness = p.brightness + 0.7
            Lighting.Ambient = C3(214, 226, 242)
            Lighting.OutdoorAmbient = C3(242, 249, 255)
            Lighting.ColorShift_Top = C3(250, 253, 255)
            Lighting.ColorShift_Bottom = C3(196, 212, 232)
            Lighting.FogColor = C3(234, 244, 255)
            Lighting.FogStart = 40
            Lighting.FogEnd = 2200
        end)
    end
    if S.shaderWater then
        local t = terrainNow()
        if t then
            pcall(function()
                t.WaterColor = p.waterColor
                t.WaterTransparency = p.waterTrans
                t.WaterReflectance = p.waterRefl
                t.WaterWaveSize = p.waterWave
            end)
            if not SH.water then
                SH.water = { terr = t, vals = {} }
            end
        end
    end
end

function Shader.restoreBase()
    local b = SH.base
    if b then
        for k, v in pairs(b) do pcall(function() Lighting[k] = v end) end
    end
    SH.base = nil
    local w = SH.water
    if w and w.terr then
        for k, v in pairs(w.vals) do pcall(function() w.terr[k] = v end) end
    end
    SH.water = nil
end

function Shader.clearFx()
    for cls, inst in pairs(SH.fx) do pcall(function() inst:Destroy() end) end
    SH.fx = {}
    for _, o in ipairs(Lighting:GetChildren()) do
        local ok, mark = pcall(function() return o:GetAttribute("ZakaShader") end)
        if ok and mark == true then pcall(function() o:Destroy() end) end
    end
end

local function fxOff(cls)
    local o = SH.fx[cls]
    if o then
        pcall(function() o:Destroy() end)
        SH.fx[cls] = nil
    end
end

local function fxOn(cls, props)
    local o = SH.fx[cls]
    if not o or not o.Parent then
        o = Instance.new(cls)
        pcall(function() o:SetAttribute("ZakaShader", true) end)
        o.Name = "ZakaShader_" .. cls
        o.Parent = Lighting
        SH.fx[cls] = o
    end
    for k, v in pairs(props) do pcall(function() o[k] = v end) end
    pcall(function() o.Enabled = true end)
    return o
end

function Shader.applyFx()
    local p = preset()
    local ccB, ccC, ccS, ccT = p.ccBright, p.ccContrast, p.ccSat, p.ccTint
    if S.shaderSnowMap then
        ccB = ccB + 0.14
        ccS = ccS - 0.16
        ccT = C3(232, 242, 255)
    end
    if S.shaderColor then
        fxOn("ColorCorrectionEffect", {
            Brightness = ccB, Contrast = ccC,
            Saturation = ccS, TintColor = ccT,
        })
    else fxOff("ColorCorrectionEffect") end

    if S.shaderBloom then
        fxOn("BloomEffect", { Intensity = p.bloomI, Size = p.bloomS, Threshold = p.bloomT })
    else fxOff("BloomEffect") end

    if S.shaderSun then
        fxOn("SunRaysEffect", { Intensity = p.sunI, Spread = p.sunS })
    else fxOff("SunRaysEffect") end

    if S.shaderAtmos then
        fxOn("Atmosphere", {
            Density = p.atmoD, Offset = p.atmoO, Color = p.atmoC,
            Decay = p.atmoDecay, Glare = p.atmoGlare, Haze = p.atmoHaze,
        })
    else fxOff("Atmosphere") end
end

-- --------- mưa rơi (chỉ máy bạn thấy) ---------
function Shader.startRain()
    if SH.rainGui and SH.rainGui.Parent then return end
    local sg = Instance.new("ScreenGui")
    sg.Name = "ZakaShaderRain"
    sg.ResetOnSpawn = false
    sg.IgnoreGuiInset = true
    sg.DisplayOrder = 450
    pcall(function() sg.Parent = gethui() end)
    if not sg.Parent then pcall(function() sg.Parent = LP:WaitForChild("PlayerGui") end) end
    if not sg.Parent then return end

    SH.rainGui = sg
    SH.drops = {}
    local W, H = 1280, 720
    pcall(function()
        local cam = Workspace.CurrentCamera
        if cam then W, H = cam.ViewportSize.X, cam.ViewportSize.Y end
    end)
    if W < 10 then W = 1280 end
    if H < 10 then H = 720 end

    for i = 1, 90 do
        local len = math.random(34, 92)
        local f = Instance.new("Frame")
        f.AnchorPoint = Vector2.new(0.5, 0.5)
        f.Size = UDim2.fromOffset(3.6, len)
        f.Rotation = -11
        f.BackgroundColor3 = Color3.fromRGB(206, 224, 255)
        f.BackgroundTransparency = 0.50 + math.random() * 0.28
        f.BorderSizePixel = 0
        f.Parent = sg
        SH.drops[i] = {
            f = f, x = math.random() * W, y = math.random() * H,
            sp = 700 + len * 9 + math.random() * 420, len = len,
        }
    end

    SH.rainOn = true
    task.spawn(function()
        local last = clock()
        while SH.rainOn do
            local now = clock()
            local dt = math.min(now - last, 0.12)
            last = now
            local W2, H2 = W, H
            pcall(function()
                local cam = Workspace.CurrentCamera
                if cam then W2, H2 = cam.ViewportSize.X, cam.ViewportSize.Y end
            end)
            for i = 1, #SH.drops do
                local d = SH.drops[i]
                d.y = d.y + d.sp * dt
                d.x = d.x + d.sp * 0.085 * dt
                if d.y > H2 + d.len then
                    d.y = -d.len
                    d.x = math.random() * W2
                end
                if d.x > W2 + 12 then d.x = -12 end
                d.f.Position = UDim2.fromOffset(d.x, d.y)
            end
            task.wait(1 / 35)
        end
    end)
end

function Shader.stopRain()
    SH.rainOn = false
    local g = SH.rainGui
    SH.rainGui, SH.drops = nil, {}
    if g then pcall(function() g:Destroy() end) end
end

-- --------- tuyết rơi (Giáng sinh · chỉ máy bạn thấy) ---------
-- 130 bông tuyết tròn: 1/3 bông to ở gần (rơi nhanh, mờ nhẹ), còn lại bông nhỏ ở xa (rơi chậm).
-- Mỗi bông lắc ngang theo sin lệch pha -> nhìn tự nhiên, không rơi kiểu thẳng đơ.
function Shader.startSnow()
    if SH.snowGui and SH.snowGui.Parent then return end
    local sg = Instance.new("ScreenGui")
    sg.Name = "ZakaShaderSnow"
    sg.ResetOnSpawn = false
    sg.IgnoreGuiInset = true
    sg.DisplayOrder = 448
    pcall(function() sg.Parent = gethui() end)
    if not sg.Parent then pcall(function() sg.Parent = LP:WaitForChild("PlayerGui") end) end
    if not sg.Parent then return end

    SH.snowGui = sg
    SH.flakes = {}
    local W, H = 1280, 720
    pcall(function()
        local cam = Workspace.CurrentCamera
        if cam then W, H = cam.ViewportSize.X, cam.ViewportSize.Y end
    end)
    if W < 10 then W = 1280 end
    if H < 10 then H = 720 end

    for i = 1, 130 do
        local near = (i % 3 == 0)
        local size = near and math.random(6, 10) or math.random(2, 5)
        local f = Instance.new("Frame")
        f.AnchorPoint = Vector2.new(0.5, 0.5)
        f.Size = UDim2.fromOffset(size, size)
        f.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        f.BackgroundTransparency = near and (0.34 + math.random() * 0.22)
            or (0.22 + math.random() * 0.26)
        f.BorderSizePixel = 0
        f.Parent = sg
        local c = Instance.new("UICorner")
        c.CornerRadius = UDim.new(1, 0)
        c.Parent = f
        SH.flakes[i] = {
            f = f, x = math.random() * W, y = math.random() * H,
            sp = near and (110 + math.random() * 90) or (46 + math.random() * 62),
            sway = 12 + math.random() * 34,
            phase = math.random() * 6.283,
            siz = size,
        }
    end

    SH.snowOn = true
    task.spawn(function()
        local last = clock()
        while SH.snowOn do
            local now = clock()
            local dt = math.min(now - last, 0.12)
            last = now
            local W2, H2 = W, H
            pcall(function()
                local cam = Workspace.CurrentCamera
                if cam then W2, H2 = cam.ViewportSize.X, cam.ViewportSize.Y end
            end)
            for i = 1, #SH.flakes do
                local d = SH.flakes[i]
                d.y = d.y + d.sp * dt
                d.phase = d.phase + dt * 1.4
                d.x = d.x + math.sin(d.phase) * d.sway * dt
                if d.y > H2 + d.siz then
                    d.y = -d.siz
                    d.x = math.random() * W2
                end
                if d.x < -14 then d.x = W2 + 14 elseif d.x > W2 + 14 then d.x = -14 end
                d.f.Position = UDim2.fromOffset(d.x, d.y)
            end
            task.wait(1 / 30)
        end
    end)
end

function Shader.stopSnow()
    SH.snowOn = false
    local g = SH.snowGui
    SH.snowGui, SH.flakes = nil, {}
    if g then pcall(function() g:Destroy() end) end
end

--==================================================================
-- M5d · SẤM SÉT  (1–3 giây đánh 1 lần · trên trời hoặc xuống đất)
--   Tia chớp dựng bằng part Neon trong thế giới thật (chỉ máy bạn thấy)
--==================================================================
local Thunder = {}
local TH = {
    gui = nil, flash = nil, tw = nil,
    folder = nil, bolts = {},
    on = false, nextAt = 0, runId = 0,
}

local TH_RATE = {
    dense  = { 0.5, 1.0, "0.5 – 1 giây" },
    std    = { 1.0, 3.0, "1 – 3 giây" },
    sparse = { 3.0, 6.0, "3 – 6 giây" },
}

local function thRate()
    return TH_RATE[S.thunderRate] or TH_RATE.std
end

local function thBasePos()
    local ch = LP.Character
    local hrp = ch and ch:FindFirstChild("HumanoidRootPart")
    if hrp then return hrp.Position end
    local cam = Workspace.CurrentCamera
    if cam then return cam.CFrame.Position end
    return Vector3.new(0, 60, 0)
end

local function thFolder()
    if TH.folder and TH.folder.Parent then return TH.folder end
    local f = Instance.new("Folder")
    f.Name = "ZakaThunderBolts"
    f.Parent = Workspace
    TH.folder = f
    return f
end

local function thGui()
    if TH.gui and TH.gui.Parent then return TH.gui end
    local sg = Instance.new("ScreenGui")
    sg.Name = "ZakaThunderFlash"
    sg.ResetOnSpawn = false
    sg.IgnoreGuiInset = true
    sg.DisplayOrder = 470
    pcall(function() sg.Parent = gethui() end)
    if not sg.Parent then
        pcall(function() sg.Parent = LP:WaitForChild("PlayerGui") end)
    end
    if not sg.Parent then return nil end
    local fl = Instance.new("Frame")
    fl.Name = "Flash"
    fl.Size = UDim2.fromScale(1, 1)
    fl.BackgroundColor3 = Color3.fromRGB(212, 232, 255)
    fl.BackgroundTransparency = 1
    fl.BorderSizePixel = 0
    fl.ZIndex = 5
    fl.Parent = sg
    TH.gui, TH.flash = sg, fl
    return sg
end

-- chớp sáng màn hình: power 0..1 (càng lớn càng sáng, có trần cho khỏi chói)
function Thunder.flash(power)
    local gui = thGui()
    if not gui then return end
    local fl = TH.flash
    if not fl or not fl.Parent then return end
    power = math.clamp(power or 1, 0, 1)
    if TH.tw then pcall(function() TH.tw:Cancel() end) end
    fl.BackgroundTransparency = 1 - 0.38 * power
    TH.tw = TweenService:Create(fl, TweenInfo.new(0.34, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
        { BackgroundTransparency = 1 })
    pcall(function() TH.tw:Play() end)
end

-- nháy sáng cảnh vật (giây lát rồi trả lại như cũ)
function Thunder.pulse(add)
    local ok, b0 = pcall(function() return Lighting.Brightness end)
    if not ok or type(b0) ~= "number" then return end
    pcall(function() Lighting.Brightness = math.clamp(b0 + (add or 1), 0, 24) end)
    task.delay(0.10, function()
        pcall(function() Lighting.Brightness = b0 end)
    end)
end

local function thSeg(folder, a, b, thick, color)
    local d = b - a
    local len = d.Magnitude
    if len < 0.08 then return nil end
    local p = Instance.new("Part")
    p.Name = "ZakaBolt"
    p.Anchored = true
    p.CanCollide = false
    p.CanQuery = false
    p.CanTouch = false
    p.CastShadow = false
    p.Material = Enum.Material.Neon
    p.Color = color
    p.Transparency = 0
    p.Size = Vector3.new(thick, thick, len)
    local ok = pcall(function() p.CFrame = CFrame.lookAt(a + d * 0.5, b) end)
    if not ok then pcall(function() p.CFrame = CFrame.new(a + d * 0.5) end) end
    p.Parent = folder
    return p
end

-- vẽ 1 tia chớp ngoằn ngoèo + nhánh phụ (depth tối đa 1)
local function thBolt(folder, from, to, thick, color, depth)
    depth = depth or 0
    local segs = 9 + math.random(0, 3)
    local prev = from
    local pts = {}
    for i = 1, segs do
        local t = i / segs
        local pt = from + (to - from) * t
        if i < segs then
            local amp = thick * 7
            pt = pt + Vector3.new((math.random() - 0.5) * amp, 0, (math.random() - 0.5) * amp)
        else
            pt = to
        end
        local s = thSeg(folder, prev, pt, thick, color)
        if s then table.insert(TH.bolts, s) end
        prev = pt
        table.insert(pts, pt)
    end
    if depth < 1 and #pts >= 5 then
        local idx = 2 + math.random(0, #pts - 4)
        local startPt = pts[idx]
        local side = (math.random() < 0.5) and -1 or 1
        local tip = startPt + Vector3.new(side * thick * 16, -thick * 10 - math.random() * 22,
            (math.random() - 0.5) * thick * 14)
        thBolt(folder, startPt, tip, thick * 0.55, color, depth + 1)
    end
end

function Thunder.sweep(after)
    task.delay(after or 0.4, function()
        for i = #TH.bolts, 1, -1 do
            local o = TH.bolts[i]
            if o then pcall(function() o:Destroy() end) end
            TH.bolts[i] = nil
        end
    end)
end

-- 🌩️ đánh xuống đất: dò mặt đất bằng ray rồi cắm tia từ trên cao xuống
function Thunder.strikeGround()
    local folder = thFolder()
    local base = thBasePos()
    local ang = math.random() * math.pi * 2
    local dist = 26 + math.random() * 72
    local px = base.X + math.cos(ang) * dist
    local pz = base.Z + math.sin(ang) * dist
    local top = Vector3.new(px, base.Y + 235, pz)

    local hitY = base.Y - 6
    pcall(function()
        local rp = RaycastParams.new()
        local filter = { folder }
        local ch = LP.Character
        if ch then table.insert(filter, ch) end
        pcall(function()
            rp.FilterType = Enum.RaycastFilterType.Exclude
            rp.FilterDescendantsInstances = filter
            rp.IgnoreWater = true
        end)
        local hit = Workspace:Raycast(top, Vector3.new(0, -1400, 0), rp)
        if hit and hit.Position then hitY = hit.Position.Y end
    end)

    local ground = Vector3.new(px, hitY, pz)
    thBolt(folder, top, ground, 1.55, Color3.fromRGB(216, 238, 255))

    pcall(function()
        local glow = Instance.new("Part")
        glow.Name = "ZakaBoltGlow"
        glow.Shape = Enum.PartType.Ball
        glow.Anchored = true
        glow.CanCollide = false
        glow.CanQuery = false
        glow.CanTouch = false
        glow.CastShadow = false
        glow.Material = Enum.Material.Neon
        glow.Color = Color3.fromRGB(168, 212, 255)
        glow.Transparency = 0.35
        glow.Size = Vector3.new(7, 7, 7)
        glow.CFrame = CFrame.new(ground)
        glow.Parent = folder
        table.insert(TH.bolts, glow)
        local lt = Instance.new("PointLight")
        lt.Brightness = 5
        lt.Range = 70
        lt.Color = Color3.fromRGB(200, 228, 255)
        lt.Parent = glow
        task.delay(0.22, function() pcall(function() lt.Brightness = 0 end) end)
    end)

    Thunder.flash(1.0)
    Thunder.pulse(2.2)
    Thunder.sweep(0.45)
end

-- ☁️ đánh trên trời: tia ngang giữa mây, không chạm đất
function Thunder.strikeSky()
    local folder = thFolder()
    local base = thBasePos()
    local y = base.Y + 200 + math.random() * 140
    local ax = base.X + (math.random() - 0.5) * 260
    local az = base.Z + (math.random() - 0.5) * 260
    local dir = (math.random() < 0.5) and -1 or 1
    local a = Vector3.new(ax, y, az)
    local b = Vector3.new(ax + dir * (90 + math.random() * 170),
        y + (math.random() - 0.5) * 70, az + (math.random() - 0.5) * 160)
    thBolt(folder, a, b, 1.2, Color3.fromRGB(188, 216, 255))
    Thunder.flash(0.55)
    Thunder.pulse(1.1)
    Thunder.sweep(0.38)
end

function Thunder.strikeNow()
    if not thGui() then return end
    if math.random() < 0.6 then
        pcall(Thunder.strikeGround)
    else
        pcall(Thunder.strikeSky)
    end
end

function Thunder.start()
    if TH.on then return end
    if not thGui() then return end
    TH.on = true
    TH.runId = TH.runId + 1
    local id = TH.runId
    TH.nextAt = clock() + 0.5 + math.random() * 0.7
    task.spawn(function()
        while TH.on and TH.runId == id do
            local left = TH.nextAt - clock()
            if left > 0 then
                task.wait(math.min(left, 0.25))
            else
                local g, s = S.thunderGround, S.thunderSky
                local kind = "ground"
                if g == false and s == false then
                    kind = "ground"
                elseif g == false then
                    kind = "sky"
                elseif s == false then
                    kind = "ground"
                elseif math.random() < 0.6 then
                    kind = "ground"
                else
                    kind = "sky"
                end
                if kind == "sky" then
                    pcall(Thunder.strikeSky)
                else
                    pcall(Thunder.strikeGround)
                end
                if not (TH.gui and TH.gui.Parent) then pcall(thGui) end
                local r = thRate()
                TH.nextAt = clock() + r[1] + math.random() * (r[2] - r[1])
            end
        end
    end)
end

function Thunder.stop()
    TH.on = false
    TH.runId = TH.runId + 1
    for i = #TH.bolts, 1, -1 do
        local o = TH.bolts[i]
        if o then pcall(function() o:Destroy() end) end
    end
    TH.bolts = {}
    if TH.folder then pcall(function() TH.folder:Destroy() end) end
    TH.folder = nil
    if TH.tw then pcall(function() TH.tw:Cancel() end) end
    if TH.gui then pcall(function() TH.gui:Destroy() end) end
    TH.gui, TH.flash, TH.tw = nil, nil, nil
end

function Thunder.sync()
    if S.thunderOn then
        Thunder.start()
    else
        Thunder.stop()
    end
end

-- --------- ép đồ họa mức cao nhất (Full HD) ---------
function Shader.setHD(on)
    pcall(function()
        local r = settings().Rendering
        if not SH.hdSaved then SH.hdSaved = r.QualityLevel end
        r.QualityLevel = on and Enum.QualityLevel.Level10 or (SH.hdSaved or Enum.QualityLevel.Level08)
    end)
    pcall(function()
        local ugs = UserSettings():GetService("UserGameSettings")
        if not SH.ugsSaved then SH.ugsSaved = ugs.SavedQualityLevel end
        ugs.SavedQualityLevel = on and Enum.SavedQualitySetting.QualityLevel10
            or (SH.ugsSaved or Enum.SavedQualitySetting.QualityLevel07)
    end)
end

function Shader.refresh()
    if S.thunderOn then
        task.spawn(function() pcall(Thunder.start) end)
    else
        pcall(Thunder.stop)
    end
    if not S.shaderOn then
        Shader.clearFx()
        Shader.restoreBase()
        Shader.stopRain()
        Shader.stopSnow()
        return
    end
    Shader.applyBase()
    Shader.applyFx()
    if S.shaderRain then
        task.spawn(function() pcall(Shader.startRain) end)
    else
        Shader.stopRain()
    end
    if S.shaderSnow then
        task.spawn(function() pcall(Shader.startSnow) end)
    else
        Shader.stopSnow()
    end
    if S.shaderHD then pcall(function() Shader.setHD(true) end) end
end

function Shader.restoreAll()
    S.shaderOn = false
    S.thunderOn = false
    S.shaderSnowGround = false
    pcall(function() GUI.paint("shaderSnowGround") end)
    pcall(SnowG.restore)
    Shader.clearFx()
    Shader.restoreBase()
    Shader.stopRain()
    Shader.stopSnow()
    pcall(Thunder.stop)
    pcall(function() Shader.setHD(false) end)
    status("Đã tắt shader · về đồ họa gốc")
end

-- giữ hiệu ứng không bị game reset (đổi thời gian / xoá post effect)
function Shader.tick()
    if not S.shaderOn then return end
    if clock() - SH.lastTick < 1.6 then return end
    SH.lastTick = clock()
    local p = preset()
    pcall(function()
        if math.abs(Lighting.ClockTime - p.clock) > 0.3 and Lighting.ClockTime > 0 then
            Lighting.ClockTime = p.clock
        end
        if math.abs(Lighting.Brightness - p.brightness) > 0.5 then
            Lighting.Brightness = p.brightness
        end
    end)
    local missing = nil
    for cls, o in pairs(SH.fx) do
        if not o.Parent then missing = true break end
    end
    if missing then pcall(Shader.applyFx) end
    if S.shaderSnow and (not SH.snowGui or not SH.snowGui.Parent) then
        pcall(function() Shader.startSnow() end)
    end
    if S.shaderSnowGround then pcall(SnowG.tick) end
    if S.shaderWater then
        local t = terrainNow()
        if t then
            pcall(function()
                t.WaterColor = p.waterColor
                t.WaterTransparency = p.waterTrans
                t.WaterReflectance = p.waterRefl
                t.WaterWaveSize = p.waterWave
            end)
        end
    end
end


function GUI.build()
    if GUI.root then GUI.root:Destroy() end
    TOGGLES = {}

    local gui = Instance.new("ScreenGui")
    gui.Name = "FixLagUI"
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.DisplayOrder = 999
    pcall(function() gui.Parent = gethui() end)
    if not gui.Parent then gui.Parent = LP:WaitForChild("PlayerGui") end
    GUI.root = gui
    pcall(function() getgenv().FixLag = gui end)

    local main = Instance.new("Frame")
    main.Size = UDim2.fromOffset(320, 452)
    main.Position = UDim2.new(0, 14, 0, 66)
    main.BackgroundColor3 = C.bg
    main.BackgroundTransparency = 0.28
    main.BorderSizePixel = 0
    main.ClipsDescendants = true
    main.Parent = gui
    corner(main, 14)
    GUI.main = main

    -- ===== nền: video nếu có ID, không thì nền động =====
    local spriteSrc = localAsset(SPRITE_FILE)
    if spriteSrc == nil and SPRITE_ID ~= "" then
        spriteSrc = "rbxassetid://" .. SPRITE_ID
    end

    if spriteSrc ~= nil then
        local img = Instance.new("ImageLabel")
        img.Size = UDim2.new(1, 0, 1, 0)
        img.BackgroundTransparency = 1
        img.Image = spriteSrc
        img.ScaleType = Enum.ScaleType.Crop
        img.ImageRectSize = Vector2.new(SPRITE_W, SPRITE_H)
        img.ImageRectOffset = Vector2.new(0, 0)
        img.Parent = main

        -- phát 64 khung lặp vô hạn (như video)
        local total = SPRITE_COLS * SPRITE_ROWS
        task.spawn(function()
            local i = 0
            while img.Parent do
                local col = i % SPRITE_COLS
                local row = math.floor(i / SPRITE_COLS)
                img.ImageRectOffset = Vector2.new(col * SPRITE_W, row * SPRITE_H)
                i = (i + 1) % total
                task.wait(1 / SPRITE_FPS)
            end
        end)

        local veil2 = Instance.new("Frame")
        veil2.Size = UDim2.new(1, 0, 1, 0)
        veil2.BackgroundColor3 = C.bg
        veil2.BackgroundTransparency = 0.35
        veil2.BorderSizePixel = 0
        veil2.Parent = main
    elseif VIDEO_ID ~= "" then
        local vf = Instance.new("VideoFrame")
        vf.Size = UDim2.new(1, 0, 1, 0)
        vf.BackgroundTransparency = 1
        vf.Video = "rbxassetid://" .. VIDEO_ID
        vf.Playing = true
        vf.Looped = true
        vf.Volume = 0
        vf.Parent = main

        local veil = Instance.new("Frame")
        veil.Size = UDim2.new(1, 0, 1, 0)
        veil.BackgroundColor3 = C.bg
        veil.BackgroundTransparency = 0.30
        veil.BorderSizePixel = 0
        veil.Parent = main
    else
        local bg = Instance.new("Frame")
        bg.Size = UDim2.new(1, 0, 1, 0)
        bg.BackgroundColor3 = C.panel
        bg.BorderSizePixel = 0
        bg.Parent = main

        local bgGrad = Instance.new("UIGradient")
        bgGrad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(252, 248, 236)),
            ColorSequenceKeypoint.new(0.35, Color3.fromRGB(244, 232, 196)),
            ColorSequenceKeypoint.new(0.65, Color3.fromRGB(252, 248, 236)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(240, 226, 186)),
        })
        bgGrad.Rotation = 25
        bgGrad.Parent = bg

        -- dải màu chạy qua lại
        task.spawn(function()
            local dir = 1
            while bg.Parent do
                bgGrad.Offset = Vector2.new(0, 0)
                TweenService:Create(bgGrad, TweenInfo.new(4, Enum.EasingStyle.Sine), {
                    Offset = Vector2.new(dir * 0.35, dir * 0.35),
                }):Play()
                task.wait(4.1)
                dir = -dir
            end
        end)
    end

    -- viền neon phát sáng (tím -> xanh), quay chậm
    local glowOuter = Instance.new("UIStroke")
    glowOuter.Thickness = 6
    glowOuter.Transparency = 0.72
    glowOuter.Parent = main
    local gOuter = Instance.new("UIGradient")
    gOuter.Color = ColorSequence.new(Color3.fromRGB(168, 85, 247), Color3.fromRGB(59, 130, 246))
    gOuter.Rotation = 45
    gOuter.Parent = glowOuter

    local edge = Instance.new("UIStroke")
    edge.Thickness = 1.6
    edge.Transparency = 0.05
    edge.Parent = main
    local gEdge = Instance.new("UIGradient")
    gEdge.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0.00, Color3.fromRGB(196, 132, 252)),
        ColorSequenceKeypoint.new(0.50, Color3.fromRGB(96, 165, 250)),
        ColorSequenceKeypoint.new(1.00, Color3.fromRGB(196, 132, 252)),
    })
    gEdge.Parent = edge

    task.spawn(function()
        while edge.Parent do
            gEdge.Rotation = 0
            TweenService:Create(gEdge, TweenInfo.new(4, Enum.EasingStyle.Linear), {
                Rotation = 360,
            }):Play()
            task.wait(4.05)
        end
    end)

    GUI.main = main

    -- ===== nền: video nếu có ID, không thì nền động =====
    local spriteSrc = localAsset(SPRITE_FILE)
    if spriteSrc == nil and SPRITE_ID ~= "" then
        spriteSrc = "rbxassetid://" .. SPRITE_ID
    end

    if spriteSrc ~= nil then
        local img = Instance.new("ImageLabel")
        img.Size = UDim2.new(1, 0, 1, 0)
        img.BackgroundTransparency = 1
        img.Image = spriteSrc
        img.ScaleType = Enum.ScaleType.Crop
        img.ImageRectSize = Vector2.new(SPRITE_W, SPRITE_H)
        img.ImageRectOffset = Vector2.new(0, 0)
        img.Parent = main

        -- phát 64 khung lặp vô hạn (như video)
        local total = SPRITE_COLS * SPRITE_ROWS
        task.spawn(function()
            local i = 0
            while img.Parent do
                local col = i % SPRITE_COLS
                local row = math.floor(i / SPRITE_COLS)
                img.ImageRectOffset = Vector2.new(col * SPRITE_W, row * SPRITE_H)
                i = (i + 1) % total
                task.wait(1 / SPRITE_FPS)
            end
        end)

        local veil2 = Instance.new("Frame")
        veil2.Size = UDim2.new(1, 0, 1, 0)
        veil2.BackgroundColor3 = C.bg
        veil2.BackgroundTransparency = 0.35
        veil2.BorderSizePixel = 0
        veil2.Parent = main
    elseif VIDEO_ID ~= "" then
        local vf = Instance.new("VideoFrame")
        vf.Size = UDim2.new(1, 0, 1, 0)
        vf.BackgroundTransparency = 1
        vf.Video = "rbxassetid://" .. VIDEO_ID
        vf.Playing = true
        vf.Looped = true
        vf.Volume = 0
        vf.Parent = main

        local veil = Instance.new("Frame")
        veil.Size = UDim2.new(1, 0, 1, 0)
        veil.BackgroundColor3 = C.bg
        veil.BackgroundTransparency = 0.30
        veil.BorderSizePixel = 0
        veil.Parent = main
    else
        local bg = Instance.new("Frame")
        bg.Size = UDim2.new(1, 0, 1, 0)
        bg.BackgroundColor3 = C.panel
        bg.BorderSizePixel = 0
        bg.Parent = main

        local bgGrad = Instance.new("UIGradient")
        bgGrad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(252, 248, 236)),
            ColorSequenceKeypoint.new(0.35, Color3.fromRGB(244, 232, 196)),
            ColorSequenceKeypoint.new(0.65, Color3.fromRGB(252, 248, 236)),
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(240, 226, 186)),
        })
        bgGrad.Rotation = 25
        bgGrad.Parent = bg

        -- dải màu chạy qua lại
        task.spawn(function()
            local dir = 1
            while bg.Parent do
                bgGrad.Offset = Vector2.new(0, 0)
                TweenService:Create(bgGrad, TweenInfo.new(4, Enum.EasingStyle.Sine), {
                    Offset = Vector2.new(dir * 0.35, dir * 0.35),
                }):Play()
                task.wait(4.1)
                dir = -dir
            end
        end)
    end

    -- viền cầu vồng quay quanh menu
    local rainbow = Instance.new("UIStroke")
    rainbow.Thickness = 2
    rainbow.Transparency = 0
    rainbow.Parent = main

    local rgrad = Instance.new("UIGradient")
    rgrad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0.00, Color3.fromRGB(255, 70, 70)),
        ColorSequenceKeypoint.new(0.17, Color3.fromRGB(255, 170, 60)),
        ColorSequenceKeypoint.new(0.33, Color3.fromRGB(255, 240, 90)),
        ColorSequenceKeypoint.new(0.50, Color3.fromRGB(90, 230, 120)),
        ColorSequenceKeypoint.new(0.67, Color3.fromRGB(80, 210, 255)),
        ColorSequenceKeypoint.new(0.83, Color3.fromRGB(120, 120, 255)),
        ColorSequenceKeypoint.new(1.00, Color3.fromRGB(230, 100, 255)),
    })
    rgrad.Parent = rainbow

    task.spawn(function()
        while rainbow.Parent do
            rgrad.Rotation = 0
            TweenService:Create(rgrad, TweenInfo.new(3, Enum.EasingStyle.Linear), {
                Rotation = 360,
            }):Play()
            task.wait(3.05)
        end
    end)

    local head = Instance.new("Frame")
    head.Size = UDim2.new(1, 0, 0, 44)
    head.BackgroundColor3 = Color3.fromRGB(13, 12, 30)
    head.BackgroundTransparency = 0.25
    head.BorderSizePixel = 0
    head.Parent = main
    corner(head, 14)
    drag(main, head)

    local logo = Instance.new("Frame")
    logo.Size = UDim2.fromOffset(24, 24)
    logo.Position = UDim2.new(0, 10, 0, 10)
    logo.BackgroundColor3 = C.acc
    logo.BorderSizePixel = 0
    logo.Parent = head
    corner(logo, 8)
    grad(logo, C.acc, C.acc2)

    local li = Instance.new("TextLabel")
    li.Size = UDim2.new(1, 0, 1, 0)
    li.BackgroundTransparency = 1
    li.Text = "⚡"
    li.TextSize = 13
    li.Font = Enum.Font.GothamBold
    li.TextColor3 = Color3.fromRGB(255, 255, 255)
    li.Parent = logo

    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -110, 0, 15)
    title.Position = UDim2.new(0, 42, 0, 8)
    title.BackgroundTransparency = 1
    title.Text = "SCRIPT FIX LAG · DUY"
    title.Font = Enum.Font.GothamBlack
    title.TextSize = 13
    title.TextStrokeTransparency = 0.65
    title.TextStrokeColor3 = Color3.fromRGB(168, 85, 247)
    title.TextColor3 = C.txt
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = head

    local sub = Instance.new("TextLabel")
    sub.Size = UDim2.new(1, -110, 0, 13)
    sub.Position = UDim2.new(0, 42, 0, 23)
    sub.BackgroundTransparency = 1
    sub.Text = "v3.3 · by Duy"
    sub.Font = Enum.Font.Gotham
    sub.TextSize = 10
    sub.TextColor3 = C.dim
    sub.TextXAlignment = Enum.TextXAlignment.Left
    sub.Parent = head

    local minBtn = Instance.new("TextButton")
    minBtn.Size = UDim2.fromOffset(21, 21)
    minBtn.Position = UDim2.new(1, -52, 0, 12)
    minBtn.BackgroundColor3 = C.card
    minBtn.Text = "–"
    minBtn.Font = Enum.Font.GothamBold
    minBtn.TextSize = 12
    minBtn.TextColor3 = C.txt
    minBtn.BorderSizePixel = 0
    minBtn.AutoButtonColor = false
    minBtn.Parent = head
    corner(minBtn, 7)

    local closeBtn = Instance.new("TextButton")
    closeBtn.Size = UDim2.fromOffset(21, 21)
    closeBtn.Position = UDim2.new(1, -27, 0, 12)
    closeBtn.BackgroundColor3 = C.card
    closeBtn.Text = "x"
    closeBtn.Font = Enum.Font.GothamBold
    closeBtn.TextSize = 11
    closeBtn.TextColor3 = Color3.fromRGB(255, 120, 120)
    closeBtn.BorderSizePixel = 0
    closeBtn.AutoButtonColor = false
    closeBtn.Parent = head
    corner(closeBtn, 6)
    local closeStroke = Instance.new("UIStroke")
    closeStroke.Color = Color3.fromRGB(239, 68, 68)
    closeStroke.Thickness = 1
    closeStroke.Transparency = 0.2
    closeStroke.Parent = closeBtn

    local search = Instance.new("TextBox")
    search.Size = UDim2.new(1, -20, 0, 26)
    search.Position = UDim2.new(0, 10, 0, 50)
    search.BackgroundColor3 = C.card
    search.BackgroundTransparency = 0.2
    search.BorderSizePixel = 0
    search.Font = Enum.Font.Gotham
    search.TextSize = 12
    search.PlaceholderText = "🔍  Tìm chức năng..."
    search.Text = ""
    search.ClearTextOnFocus = false
    search.TextColor3 = C.txt
    search.TextXAlignment = Enum.TextXAlignment.Left
    search.Parent = main
    corner(search, 8)
    stroke(search, C.line, 0.2)

    -- ===== THANH TAB (FIX LAG · SHADER · AIM · FONT) =====
    local tabBar = Instance.new("Frame")
    tabBar.Size = UDim2.new(1, -20, 0, 30)
    tabBar.Position = UDim2.new(0, 10, 0, 80)
    tabBar.BackgroundTransparency = 1
    tabBar.Parent = main

    local tblay = Instance.new("UIListLayout")
    tblay.FillDirection = Enum.FillDirection.Horizontal
    tblay.Padding = UDim.new(0, 4)
    tblay.SortOrder = Enum.SortOrder.LayoutOrder
    tblay.Parent = tabBar

    local TABS, TAB_ORDER = {}, {}
    local rows = {}
    local rowTab = setmetatable({}, { __mode = "k" })
    local curTab = "lag"
    local sc = nil
    local o = 0

    local function addRow(r)
        rows[#rows + 1] = r
        rowTab[r] = curTab
    end

    local function newTab(id, label)
        -- khung cuộn riêng cho từng tab
        local s = Instance.new("ScrollingFrame")
        s.Size = UDim2.new(1, -16, 1, -204)
        s.Position = UDim2.new(0, 8, 0, 116)
        s.BackgroundTransparency = 1
        s.BorderSizePixel = 0
        s.ScrollBarThickness = 3
        s.ScrollBarImageColor3 = C.acc
        s.CanvasSize = UDim2.new(0, 0, 0, 0)
        s.Visible = false
        s.Parent = main
        local l = Instance.new("UIListLayout")
        l.Padding = UDim.new(0, 5)
        l.SortOrder = Enum.SortOrder.LayoutOrder
        l.Parent = s
        l:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            s.CanvasSize = UDim2.new(0, 0, 0, l.AbsoluteContentSize.Y + 8)
        end)

        local b = Instance.new("TextButton")
        b.Size = UDim2.new(0.25, -3, 1, 0)
        b.BackgroundColor3 = C.card
        b.BackgroundTransparency = 0.3
        b.Text = label
        b.Font = Enum.Font.GothamBlack
        b.TextSize = 9
        b.TextColor3 = C.dim
        b.BorderSizePixel = 0
        b.AutoButtonColor = false
        b.LayoutOrder = #TAB_ORDER + 1
        b.Parent = tabBar
        corner(b, 8)
        local gl = stroke(b, C.line, 0.35, 1)

        TABS[id] = { sc = s, btn = b, glow = gl }
        TAB_ORDER[#TAB_ORDER + 1] = id
        return s
    end

    newTab("lag",    "⚡ FIX LAG")
    newTab("shader", "🎬 SHADER")
    newTab("aim",    "🎯 AIM")
    newTab("font",   "🔤 FONT")

    local function switchTab(id)
        if not TABS[id] then return end
        curTab = id
        for tid, t in pairs(TABS) do
            local on = (tid == id)
            t.sc.Visible = on
            t.btn.BackgroundColor3 = on and C.acc or C.card
            t.btn.BackgroundTransparency = on and 0 or 0.3
            t.btn.TextColor3 = on and Color3.fromRGB(255, 255, 255) or C.dim
            if t.glow then
                t.glow.Color = on and C.acc2 or C.line
                t.glow.Transparency = on and 0.05 or 0.35
                t.glow.Thickness = on and 1.6 or 1
            end
        end
    end

    for _, tid in ipairs(TAB_ORDER) do
        TABS[tid].btn.MouseButton1Click:Connect(function()
            switchTab(tid)
            search.Text = ""
            status("Tab: " .. TABS[tid].btn.Text)
        end)
    end

    -- chon tab dang dung (moi tab dem LayoutOrder rieng tu 0)
    local function T(id)
        if TABS[id] then
            curTab = id
            sc = TABS[id].sc
        end
        o = 0
        return sc
    end

    switchTab("lag")

    T("lag")
    o = o + 1 addRow(section(sc, "⚡ Mức fix lag", o))
    o = o + 1
    addRow(miniRow(sc, { "🟢 90%", "🟡 70%", "🟠 50%", "🔴 20%", "📱" }, function(i, label)
        if label == "📱" then
            Lag.applyWeakPreset()
        else
            local map = { 90, 70, 50, 20 }
            Lag.applyLevel(map[i])
        end
    end, o))
    o = o + 1
    addRow(miniRow(sc, { "💀 XÓA ĐỒ HỌA 100%" }, function()
        Lag.applyLevel(100)
    end, o, 13))
    o = o + 1
    addRow(miniRow(sc, { "♻️ KHÔI PHỤC ĐỒ HỌA" }, function()
        Lag.restoreAll()
        for k in pairs(TOGGLES) do GUI.paint(k) end
    end, o))

    o = o + 1 addRow(section(sc, "✨ Tùy chọn hiệu ứng", o))

    local function mk(key, label, subtext, field, fn)
        o = o + 1
        local r = makeToggle(sc, key, label, subtext,
            function() return S[field] end,
            function(v)
                S[field] = v
                if fn then fn(v) end
            end, o)
        addRow(r)
    end

    mk("lagAura", "🌀  Tắt Aura", "Vòng sáng, trail trên người", "lagAura",
        function(v) if v then Lag.applyTypes() else Lag.restoreFx() end end)
    mk("lagSlash", "⚔️  Tắt Slash", "Vệt chém, model hiệu ứng chiêu", "lagSlash",
        function(v) if v then Lag.applyTypes() end end)
    mk("lagSmoke", "💨  Tắt khói / nổ", "Smoke, Fire, Explosion", "lagSmoke",
        function(v) if v then Lag.applyTypes() else Lag.restoreFx() end end)
    mk("lagCement", "🧱  Đồ họa xi măng", "Phủ xám bê tông quanh bạn", "lagCement",
        function(v) if not v then Lag.restoreCement() end end)
    mk("lagBloom", "🌫️  Tắt Bloom / Blur", "Hiệu ứng hậu kỳ", "lagBloom",
        function(v) if v then Lag.applyLight() end end)
    mk("lagShadow", "🌑  Tắt bóng đổ", "GlobalShadows = false", "lagShadow",
        function(v) if v then Lag.applyLight() end end)
    mk("lagGfx", "📉  Hạ đồ họa mức thấp nhất", "Graphics Level 1", "lagGfx",
        function(v) Lag.applyGraphics(v and "low" or "normal") end)
    mk("unlockFps", "🚀  Unlock FPS", "setfpscap 240 nếu hỗ trợ", "unlockFps",
        function(v) if v then Lag.unlockFps() end end)
    -- ===== SHADER · FULL HD + GIÁNG SINH =====
    T("shader")
    o = o + 1 addRow(section(sc, "🎬 Shader · Full HD (như ảnh)", o))

    o = o + 1
    addRow(miniRow(sc, { "🌅 NHƯ ẢNH", "☀️ NGÀY", "🌙 ĐÊM", "🌫️ SƯƠNG", "🎄 NOEL" },
        function(i)
            local map = { "sunset", "day", "night", "fog", "xmas" }
            S.shaderPreset = map[i] or "sunset"
            if not S.shaderOn then
                S.shaderOn = true
                GUI.paint("shaderOn")
            end
            -- NOEL: tự bật tuyết rơi + map phủ trắng lạnh; preset khác thì tắt
            local noel = (S.shaderPreset == "xmas")
            S.shaderSnow = noel
            S.shaderSnowMap = noel
            S.shaderSnowGround = noel
            GUI.paint("shaderSnow")
            GUI.paint("shaderSnowMap")
            GUI.paint("shaderSnowGround")
            pcall(SnowG.sync)
            S.xmasTree = noel
            GUI.paint("xmasTree")
            if noel then pcall(Xmas.build) else pcall(Xmas.clear) end
            Shader.refresh()
            status("Shader: " .. tostring(map[i] or "sunset"))
        end, o, 8))

    mk("shaderOn", "🎬  Shader Full HD", "Hoàng hôn + mưa + nước như ảnh", "shaderOn",
        function(v)
            if v then
                if S.lagBloom then
                    S.lagBloom = false
                    GUI.paint("lagBloom")
                    Lag.restoreLight()
                end
                if S.lagShadow then
                    S.lagShadow = false
                    GUI.paint("lagShadow")
                    pcall(function() Lighting.GlobalShadows = true end)
                end
                if S.lagGfx then
                    S.lagGfx = false
                    GUI.paint("lagGfx")
                    pcall(function() Lag.applyGraphics("normal") end)
                end
            end
            pcall(Shader.refresh)
        end)

    local function shaderMk(key, label, sub, field)
        mk(key, label, sub, field, function() pcall(Shader.refresh) end)
    end

    shaderMk("shaderRain", "🌧️  Mưa", "Mưa rơi trên màn hình (chỉ máy bạn)", "shaderRain")
    shaderMk("shaderWater", "🌊  Nước phản chiếu", "Mặt nước ánh vàng + gợn sóng", "shaderWater")
    shaderMk("shaderBloom", "✨  Bloom / quầng sáng", "Ánh sáng ấm tụ quanh mặt trời", "shaderBloom")
    shaderMk("shaderSun", "🌤️  SunRays", "Tia nắng tỏa từ mặt trời", "shaderSun")
    shaderMk("shaderAtmos", "🌫️  Không khí / sương xa", "Atmosphere dày, xa mờ dần", "shaderAtmos")
    shaderMk("shaderColor", "🎨  Màu phim", "Tăng tương phản + ấm như ảnh", "shaderColor")
    shaderMk("shaderHD", "📺  Full HD 10/10", "Ép đồ họa mức cao nhất", "shaderHD")

    o = o + 1 addRow(section(sc, "🎄 Giáng sinh · tuyết rơi", o))
    shaderMk("shaderSnow", "❄️  Tuyết rơi", "Tuyết bay ngang màn hình (chỉ máy bạn)", "shaderSnow")
    shaderMk("shaderSnowMap", "🏔️  Map tuyết", "Cảnh vật sáng trắng lạnh + sương tuyết", "shaderSnowMap")
    mk("shaderSnowGround", "❄️  Tuyết phủ mặt đất", "Đất, đá, nóc nhà trắng xoá (chỉ máy bạn thấy)", "shaderSnowGround",
        function() pcall(SnowG.sync) end)
    o = o + 1
    addRow(miniRow(sc, { "❄️ PHỦ LẠI NGAY", "♻️ TUYẾT TAN HẾT" }, function(i)
        if i == 1 then
            S.shaderSnowGround = true
            GUI.paint("shaderSnowGround")
            if not SG.on then pcall(SnowG.apply) end
            status("Đang phủ tuyết mặt đất quanh bạn...")
        else
            S.shaderSnowGround = false
            GUI.paint("shaderSnowGround")
            pcall(SnowG.restore)
            status("Đã cho tuyết tan · đất về màu gốc")
        end
    end, o))

    o = o + 1 addRow(section(sc, "🌲 Cây thông Noel · quanh bạn", o))
    mk("xmasTree", "🌲  Cây thông Noel", "Trồng cây thông + đèn nháy quanh bạn (chỉ máy bạn thấy)", "xmasTree",
        function(v) pcall(Xmas.sync) end)
    o = o + 1
    addRow(miniRow(sc, { "🌲 TRỒNG LẠI", "🍂 CHẶT HẾT" }, function(i)
        if i == 1 then
            S.xmasTree = true
            GUI.paint("xmasTree")
            pcall(Xmas.build)
        else
            S.xmasTree = false
            GUI.paint("xmasTree")
            pcall(Xmas.clear)
            status("Đã chặt hết cây thông")
        end
    end, o))

    mk("skyOff", "🌌  Xóa bầu trời", "Bỏ skybox mây / mặt trời · nền đen (chỉ máy bạn)", "skyOff",
        function() pcall(SkyKill.sync) end)

    -- ===== SẤM SÉT =====
    o = o + 1 addRow(section(sc, "⚡ Sấm sét · 1–3s một lần", o))

    mk("thunderOn", "⚡  Sấm sét", "Cứ 1–3 giây đánh 1 lần (chỉ máy bạn thấy)", "thunderOn",
        function() pcall(Thunder.sync) end)

    o = o + 1
    addRow(miniRow(sc, { "DỒN 0.5–1s", "CHUẨN 1–3s", "THƯA 3–6s" }, function(i)
        S.thunderRate = ({ "dense", "std", "sparse" })[i] or "std"
        TH.nextAt = 0
        local r = thRate()
        status("Sấm sét: " .. r[3])
    end, o))

    mk("thunderGround", "🌩️  Đánh xuống đất", "Tia chớp cắm xuống mặt đất quanh bạn", "thunderGround",
        function() pcall(Thunder.sync) end)
    mk("thunderSky", "☁️  Đánh trên trời", "Chớp ngang giữa mây, không chạm đất", "thunderSky",
        function() pcall(Thunder.sync) end)

    o = o + 1
    addRow(miniRow(sc, { "⚡ ĐÁNH NGAY" }, function()
        pcall(Thunder.strikeNow)
        status("Sấm sét: đánh thử")
    end, o))

    o = o + 1
    addRow(miniRow(sc, { "♻️ TẮT SHADER · VỀ GỐC" }, function()
        pcall(Shader.restoreAll)
        for k in pairs(TOGGLES) do GUI.paint(k) end
    end, o))

    -- ===== AIM CHIÊU =====
    T("aim")
    o = o + 1 addRow(section(sc, "🎯 Aim chiêu · khóa mục tiêu", o))

    o = o + 1
    local aimBar = Instance.new("Frame")
    aimBar.Size = UDim2.new(1, -8, 0, 32)
    aimBar.BackgroundColor3 = C.card
    aimBar.BackgroundTransparency = 0.22
    aimBar.BorderSizePixel = 0
    aimBar.LayoutOrder = o
    aimBar.Parent = sc
    corner(aimBar, 9)
    stroke(aimBar, C.line, 0.15)

    local aimLbl = Instance.new("TextLabel")
    aimLbl.Size = UDim2.new(1, -16, 1, 0)
    aimLbl.Position = UDim2.new(0, 10, 0, 0)
    aimLbl.BackgroundTransparency = 1
    aimLbl.Text = "🎯 Mục tiêu: --"
    aimLbl.Font = Enum.Font.GothamBold
    aimLbl.TextSize = 12
    aimLbl.TextColor3 = C.dim
    aimLbl.TextXAlignment = Enum.TextXAlignment.Left
    aimLbl.TextTruncate = Enum.TextTruncate.AtEnd
    aimLbl.Parent = aimBar
    AIM_UI.lbl = aimLbl
    addRow(aimBar)

    o = o + 1
    addRow(miniRow(sc, { "Gần nhất", "HP thấp", "Đông quái" }, function(i)
        AIM.mode = ({ "near", "hp", "crowd" })[i]
        aimScanAt = -1e9
        status("Aim: " .. ({ "gần nhất", "HP thấp", "đông quái" })[i])
    end, o))

    o = o + 1
    addRow(miniRow(sc, { "150", "300", "500", "800" }, function(i)
        AIM.range = ({ 150, 300, 500, 800 })[i]
        aimScanAt = -1e9
        status("Phạm vi aim: " .. AIM.range .. " studs")
    end, o))

    mk("aimOn", "🎯  Aim Chiêu", "Tự xoay mặt về quái · chiêu trúng", "aimOn",
        function(v) AIM.on = v if v then aimScanAt = -1e9 else Aim.reset() end end)
    mk("aimPin", "🔒  Ghim mục tiêu", "Không nhảy sang con khác", "aimPin",
        function(v) AIM.pin = v if not v then aimPinned = nil end end)
    mk("aimPlayers", "👥  Aim cả người chơi", "Thêm người chơi vào danh sách", "aimPlayers",
        function(v) AIM.players = v end)
    mk("aimSmooth", "⚡  Xoay mượt", "Tắt = khóa tức thì", "aimSmooth",
        function(v) AIM.smooth = v end)

    AIM.on, AIM.pin = S.aimOn, S.aimPin
    AIM.players, AIM.smooth = S.aimPlayers, S.aimSmooth

    -- ===== PHÔNG CHỮ =====
    T("font")
    o = o + 1 addRow(section(sc, "🔤 Phông chữ · đang dùng: GỐC (dễ đọc)", o))

    local FR1 = { "default", "gotham", "semi", "bold" }
    o = o + 1
    addRow(miniRow(sc, { "GỐC", "GOTHAM", "ĐẬM VỪA", "ĐẬM" }, function(i)
        Fonts.set(FR1[i])
    end, o, 10))

    local FR2 = { "code", "oswald", "sci", "fantasy" }
    o = o + 1
    addRow(miniRow(sc, { "CODE", "OSWALD", "SCI-FI", "FANTASY" }, function(i)
        Fonts.set(FR2[i])
    end, o))

    o = o + 1
    local idRow = Instance.new("Frame")
    idRow.Size = UDim2.new(1, -8, 0, 66)
    idRow.BackgroundColor3 = C.card
    idRow.BackgroundTransparency = 0.22
    idRow.BorderSizePixel = 0
    idRow.LayoutOrder = o
    idRow.Parent = sc
    corner(idRow, 10)
    stroke(idRow, C.line, 0.15)

    local idLbl = Instance.new("TextLabel")
    idLbl.Size = UDim2.new(1, -20, 0, 12)
    idLbl.Position = UDim2.new(0, 10, 0, 7)
    idLbl.BackgroundTransparency = 1
    idLbl.Text = "ID font .ttf riêng — dán số rồi ÁP DỤNG"
    idLbl.Font = Enum.Font.GothamBold
    idLbl.TextSize = 11
    idLbl.TextColor3 = C.dim
    idLbl.TextXAlignment = Enum.TextXAlignment.Left
    idLbl.TextTruncate = Enum.TextTruncate.AtEnd
    idLbl.Parent = idRow

    local idBox = Instance.new("TextBox")
    idBox.Size = UDim2.new(1, -98, 0, 28)
    idBox.Position = UDim2.new(0, 10, 0, 26)
    idBox.BackgroundColor3 = C.panel
    idBox.BackgroundTransparency = 0.15
    idBox.BorderSizePixel = 0
    idBox.Font = Enum.Font.Gotham
    idBox.TextSize = 12
    idBox.PlaceholderText = "vd: 1234567890"
    idBox.Text = Fonts.currentId()
    idBox.ClearTextOnFocus = false
    idBox.TextColor3 = C.txt
    idBox.TextXAlignment = Enum.TextXAlignment.Left
    idBox.Parent = idRow
    corner(idBox, 8)
    stroke(idBox, C.line, 0.25)

    local idBtn = Instance.new("TextButton")
    idBtn.Size = UDim2.new(0, 76, 0, 28)
    idBtn.Position = UDim2.new(1, -86, 0, 26)
    idBtn.BackgroundColor3 = C.acc
    idBtn.BorderSizePixel = 0
    idBtn.Text = "ÁP DỤNG"
    idBtn.Font = Enum.Font.GothamBlack
    idBtn.TextSize = 10
    idBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    idBtn.AutoButtonColor = false
    idBtn.Parent = idRow
    corner(idBtn, 8)

    idBtn.MouseButton1Click:Connect(function()
        Fonts.setId(idBox.Text)
        idBox.Text = Fonts.currentId()
    end)
    addRow(idRow)

    mk("fontGame", "🎮  Áp font lên UI game", "Đổi font chữ Blox Fruits (chỉ máy bạn)", "fontGame",
        function(v)
            if v then
                Fonts.ensureLoop()
                task.spawn(function() pcall(Fonts.applyGame) end)
            else
                Fonts.restoreGame()
            end
        end)

    search:GetPropertyChangedSignal("Text"):Connect(function()
        local q = string.lower(search.Text or "")
        local hit = {}
        for _, r in ipairs(rows) do
            local txt = ""
            for _, c in ipairs(r:GetChildren()) do
                if c:IsA("TextLabel") or c:IsA("TextButton") then
                    txt = txt .. " " .. string.lower((string.gsub(c.Text or "", "<[^>]*>", "")))
                end
            end
            local match = (q == "") or (string.find(txt, q, 1, true) ~= nil)
            r.Visible = match
            if match and q ~= "" then
                local tid = rowTab[r]
                if tid then hit[tid] = (hit[tid] or 0) + 1 end
            end
        end
        -- dang o tab khong co ket qua thi nhay sang tab co ket qua
        if q ~= "" and (hit[curTab] or 0) == 0 then
            for _, tid in ipairs(TAB_ORDER) do
                if (hit[tid] or 0) > 0 then
                    switchTab(tid)
                    break
                end
            end
        end
    end)

    -- telemetry
    local tel = Instance.new("Frame")
    tel.Size = UDim2.new(1, -20, 0, 56)
    tel.Position = UDim2.new(0, 10, 1, -72)
    tel.BackgroundColor3 = C.panel
    tel.BackgroundTransparency = 0.25
    tel.BorderSizePixel = 0
    tel.Parent = main
    corner(tel, 10)
    stroke(tel, C.line, 0.15)

    local function cell(label, x, y, w)
        local f = Instance.new("Frame")
        f.Size = UDim2.new(w, -6, 0.5, -4)
        f.Position = UDim2.new(x, 4, y, 2)
        f.BackgroundColor3 = C.card
        f.BackgroundTransparency = 0.25
        f.BorderSizePixel = 0
        f.Parent = tel
        corner(f, 7)
        local l = Instance.new("TextLabel")
        l.Size = UDim2.new(1, -8, 0, 10)
        l.Position = UDim2.new(0, 6, 0, 3)
        l.BackgroundTransparency = 1
        l.Text = label
        l.Font = Enum.Font.GothamBold
        l.TextSize = 9
        l.TextColor3 = C.dim
        l.TextXAlignment = Enum.TextXAlignment.Left
        l.Parent = f
        local v = Instance.new("TextLabel")
        v.Size = UDim2.new(1, -8, 0, 14)
        v.Position = UDim2.new(0, 6, 0, 14)
        v.BackgroundTransparency = 1
        v.Text = "--"
        v.Font = Enum.Font.GothamBlack
        v.TextSize = 13
        v.TextColor3 = C.txt
        v.TextXAlignment = Enum.TextXAlignment.Left
        v.Parent = f
        return v
    end

    GUI.fpsLbl = cell("🎯  FPS", 0, 0, 0.5)
    GUI.pingLbl = cell("📶  PING", 0.5, 0, 0.5)
    GUI.uptimeLbl = cell("⏱  UPTIME", 0, 0.5, 0.5)
    GUI.playerLbl = cell("👥  PLAYERS", 0.5, 0.5, 0.5)

    local st = Instance.new("Frame")
    st.Size = UDim2.new(1, -20, 0, 14)
    st.Position = UDim2.new(0, 10, 1, -14)
    st.BackgroundTransparency = 1
    st.Parent = main

    local dot = Instance.new("Frame")
    dot.Size = UDim2.fromOffset(6, 6)
    dot.Position = UDim2.new(0, 2, 0.5, -3)
    dot.BackgroundColor3 = C.ok
    dot.BorderSizePixel = 0
    dot.Parent = st
    corner(dot, 99)

    local sl = Instance.new("TextLabel")
    sl.Size = UDim2.new(1, -20, 1, 0)
    sl.Position = UDim2.new(0, 12, 0, 0)
    sl.BackgroundTransparency = 1
    sl.Text = "Ready · đã tải cài đặt"
    sl.Font = Enum.Font.Gotham
    sl.TextSize = 11
    sl.TextXAlignment = Enum.TextXAlignment.Left
    sl.TextTruncate = Enum.TextTruncate.AtEnd
    sl.TextColor3 = C.dim
    sl.Parent = st
    GUI.status = sl

    local fw = Instance.new("Frame")
    fw.Size = UDim2.fromOffset(44, 44)
    fw.Position = UDim2.new(1, -62, 0, 92)
    fw.BackgroundTransparency = 1
    fw.Parent = gui

    local fg = Instance.new("Frame")
    fg.Size = UDim2.new(1, 0, 1, 0)
    fg.BackgroundColor3 = C.acc
    fg.BorderSizePixel = 0
    fg.Parent = fw
    corner(fg, 99)
    grad(fg, C.acc, C.acc2)

    local fab = Instance.new("TextButton")
    fab.Size = UDim2.new(1, 0, 1, 0)
    fab.BackgroundTransparency = 1
    fab.Text = "⚡"
    fab.Font = Enum.Font.GothamBold
    fab.TextSize = 19
    fab.TextColor3 = Color3.fromRGB(255, 255, 255)
    fab.AutoButtonColor = false
    fab.Parent = fw

    local visible = true
    local function togglePanel()
        visible = not visible
        main.Visible = visible
    end
    fab.MouseButton1Click:Connect(togglePanel)
    minBtn.MouseButton1Click:Connect(function() main.Visible = false visible = false end)
    closeBtn.MouseButton1Click:Connect(function()
        gui:Destroy()
        pcall(function() getgenv().FixLag = nil end)
    end)
    UIS.InputBegan:Connect(function(i, gp)
        if gp then return end
        if i.KeyCode == Enum.KeyCode.RightControl then togglePanel() end
    end)
    drag(fw, fab)

    -- áp phông chữ đang chọn cho toàn menu
    pcall(Fonts.applyMenu)
end

-- FPS thật
local _last, _fps = clock(), 60
pcall(function()
    RunService.RenderStepped:Connect(function()
        local now = clock()
        local dt = now - _last
        _last = now
        if dt > 0.0001 then _fps = math.floor(1 / dt) end
    end)
end)

function GUI.updateTelemetry(uptime)
    if GUI.fpsLbl then GUI.fpsLbl.Text = tostring(_fps) end
    if GUI.pingLbl then
        pcall(function()
            local s = game:GetService("Stats")
            GUI.pingLbl.Text = tostring(math.floor(s.Network.ServerStatsItem["Data Ping"]:GetValue())) .. " ms"
        end)
    end
    if GUI.uptimeLbl then
        GUI.uptimeLbl.Text = string.format("%02d:%02d", math.floor(uptime / 60), math.floor(uptime % 60))
    end
    if GUI.playerLbl then GUI.playerLbl.Text = tostring(#Players:GetPlayers()) end
    if AIM_UI.lbl then
        AIM_UI.lbl.Text = "🎯 Mục tiêu: " .. (AIM.on and Aim.info() or "tắt")
        AIM_UI.lbl.TextColor3 = AIM.on and C.ok or C.dim
    end
    if GUI.status then GUI.status.Text = S.status end
end

--==================================================================
-- M6 · MAIN + LOOP
--==================================================================
local function start()
    GUI.build() -- no key: vào thẳng menu

    if S.running then return end
    S.running = true

    -- sấm sét bật sẵn: vào game là có (tắt trong menu nếu không thích)
    if GUI.root and S.thunderOn then
        task.spawn(function() pcall(Thunder.start) end)
    end

    -- xóa bầu trời bật sẵn (theo yêu cầu)
    if S.skyOff then
        task.spawn(function() pcall(SkyKill.apply) end)
    end

    local started = clock()
    task.spawn(function()
        local lastTel = 0
        while true do
            task.wait(0.05)
            if GUI.root and GUI.root.Parent then
                pcall(Lag.tick)
                pcall(SkyKill.tick)
                pcall(MapX.tick)
                pcall(Xmas.tick)
            pcall(Shader.tick)
                if clock() - lastTel > 0.5 then
                    lastTel = clock()
                    pcall(function() GUI.updateTelemetry(clock() - started) end)
                end
            else
                task.wait(0.2)
            end
        end
    end)
end

start()

pcall(function()
    RunService.RenderStepped:Connect(function()
        if AIM.on then pcall(Aim.tick) end
    end)
end)

pcall(function() print("SCRIPT FIX LAG v3.3 · DUY") end)
