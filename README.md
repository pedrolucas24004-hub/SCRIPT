--[[
============================================================
                 COSMIC DEMON - LOCAL V11
                    BLACK STAR EDITION
============================================================
Roblox Studio: StarterPlayer > StarterPlayerScripts
Type: LocalScript

LOCAL FEATURES:
- Red/black compact interface with left sidebar
- Internal scrolling with mouse wheel
- Independent, draggable floating demon button (👺)
- Permanent lightweight star decoration
- Player ESP overlay for OTHER players: 2D box, name, distance and health
  (optional through-wall display; tracer removed)
- Local WalkSpeed control
- Local teleport to SpawnLocation and return position
- AUXILIO tab with mouse-2 aim lock toggle and FOV circle
- Practice combo counter and NPC tag counter
- Local demo key system with 1/7/30 day and lifetime keys

IMPORTANT LIMITATIONS:
- This is a single LocalScript. Local WalkSpeed and PivotTo changes can
  be corrected by the server. This script does not bypass server authority.
- The local key database is not secure authentication. Do not sell keys
  using a client-only database.
- Use player tracking and through-wall overlays only in experiences you own or are authorized to test.
============================================================
]]

--============================================================
-- 01. SERVICES
--============================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local CollectionService = game:GetService("CollectionService")
local StarterGui = game:GetService("StarterGui")
local GuiService = game:GetService("GuiService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

--============================================================
-- 02. CONFIG
--============================================================

local CONFIG = {
    Name = "COSMIC DEMON",
    Version = "LOCAL V11",
    Width = 650,
    Height = 430,
    CompactWidth = 560,
    CompactHeight = 385,
    MenuKey = Enum.KeyCode.RightControl,
    StarCount = 32,
    ESPRate = 1 / 12,
    StarRate = 1 / 8,
    DefaultSpeed = 24,
    MinSpeed = 16,
    MaxSpeed = 32,
    DefaultCircleSize = 220,
    AimSelectionRadius = 260,
    AimSmoothness = 12,
}

local COLORS = {
    Background = Color3.fromRGB(5, 5, 7),
    Panel = Color3.fromRGB(13, 11, 14),
    Panel2 = Color3.fromRGB(22, 16, 20),
    Red = Color3.fromRGB(178, 16, 48),
    Bright = Color3.fromRGB(245, 35, 70),
    DarkRed = Color3.fromRGB(70, 7, 21),
    White = Color3.fromRGB(245, 240, 243),
    Gray = Color3.fromRGB(148, 132, 140),
    DarkGray = Color3.fromRGB(65, 55, 61),
    Green = Color3.fromRGB(70, 210, 140),
}

--============================================================
-- 03. STATE
--============================================================

local State = {
    Running = true,
    Licensed = false,
    LicensePoints = 0,
    LicenseType = "NONE",
    Expiration = nil,
    UsedKeys = {},

    MenuOpen = true,
    WaitingForKey = false,
    MenuKey = CONFIG.MenuKey,
    SelectedTab = "AUXILIO",

    Features = {
        espBox = false,
        espName = false,
        espDistance = false,
        espHealth = false,
        espWall = true,
        espTeamCheck = false,
        aimbot = false,
        hideUIs = false,
        fovCircle = false,
        crosshair = false,

        speed = false,
        trail = false,

        practiceMode = false,
        notifications = true,
        animatedBorder = true,
        transitions = true,
        compact = false,
    },

    SpeedValue = CONFIG.DefaultSpeed,
    Combo = 0,

    Character = nil,
    Humanoid = nil,
    Root = nil,
    OriginalWalkSpeed = nil,
    OriginalJumpPower = nil,
    OriginalJumpHeight = nil,

    LastPosition = nil,
    OriginalCamera = nil,
    OriginalCameraFOV = nil,

    Screen = nil,
    Main = nil,
    Floating = nil,
    MainStroke = nil,
    MainScale = nil,
    LicenseLabel = nil,
    NotificationHolder = nil,

    Pages = {},
    TabButtons = {},
    PlayerESP = {},
    Stars = {},
    Connections = {},

    LastESPUpdate = 0,
    LastStarUpdate = 0,

    FOVCircle = nil,
    Crosshair = nil,
    ComboLabel = nil,
    SpeedLabel = nil,
    SpawnLabel = nil,

    Trail = nil,
    TrailAttachments = {},

    AimTarget = nil,
    HiddenScreenGuis = {},
    CoreGuiStates = {},
    HideGuiConnection = nil,
}

--============================================================
-- 04. LOCAL DEMO LICENSES
--============================================================

local KEY_DATABASE = {}

local ONE_DAY_KEYS = {
    "KB1D-7M4Q-X9PA", "KB1D-2K8R-L5TN", "KB1D-9W3F-B6CZ",
    "KB1D-4P7N-H2YD", "KB1D-8A5X-Q3MK", "KB1D-6T2B-J9RW",
    "KB1D-3C7L-P4VF", "KB1D-5N9D-K2XA", "KB1D-1R6M-Z8QB",
    "KB1D-7F3P-W5HC", "KB1D-2X8K-N4JD", "KB1D-9B5T-M3QW",
    "KB1D-4H7C-A6PY", "KB1D-8Q2N-R5KF", "KB1D-6J9W-C3LA",
    "KB1D-3M5X-T7PB", "KB1D-5K4R-Y8ND", "KB1D-1P7A-F6CQ",
    "KB1D-7D2H-X9MW", "KB1D-2V8B-L4TN", "KB1D-9C3Q-P5RA",
    "KB1D-4W6K-J2XF", "KB1D-8N1M-B7TY", "KB1D-6A5P-Q3RC",
    "KB1D-3T9F-H4VK",
}

local SEVEN_DAY_KEYS = {
    "KB7D-X8M4-Q2PA", "KB7D-K5R9-T3WN", "KB7D-B7F2-L6YC",
    "KB7D-P4N8-H1QD", "KB7D-W3A6-Z9MK", "KB7D-C2T7-R5VX",
    "KB7D-J9Q4-M6PB", "KB7D-F1K8-Y3ND", "KB7D-A6W2-P9TC",
    "KB7D-N5X7-B4RQ",
}

local THIRTY_DAY_KEYS = {
    "KB30D-7Q4M-X9PA", "KB30D-2R8K-L5TN", "KB30D-9F3W-B6CZ",
    "KB30D-4N7P-H2YD", "KB30D-8X5A-Q3MK", "KB30D-6B2T-J9RW",
    "KB30D-3L7C-P4VF", "KB30D-5D9N-K2XA", "KB30D-1M6R-Z8QB",
    "KB30D-7P3F-W5HC",
}

local LIFETIME_KEYS = {
    "KBLIFE-X7M4-Q9PA", "KBLIFE-K2R8-L5TN", "KBLIFE-B9F3-W6CZ",
    "KBLIFE-P4N7-H2YD", "KBLIFE-Z8X5-A3MK",
}

local MASTER_KEY = "999KEY999"

local function RegisterKeys(keys, duration, points, category)
    for _, key in ipairs(keys) do
        KEY_DATABASE[key] = {
            Duration = duration,
            Points = points,
            Category = category,
        }
    end
end

RegisterKeys(ONE_DAY_KEYS, 86400, 10, "1 DIA")
RegisterKeys(SEVEN_DAY_KEYS, 604800, 25, "7 DIAS")
RegisterKeys(THIRTY_DAY_KEYS, 2592000, 40, "30 DIAS")
RegisterKeys(LIFETIME_KEYS, nil, 50, "VITALÍCIA")

--============================================================
-- 05. UTILITIES
--============================================================

local function Connect(signal, callback)
    local connection = signal:Connect(callback)
    table.insert(State.Connections, connection)
    return connection
end

local function New(className, properties, parent)
    local object = Instance.new(className)
    for property, value in pairs(properties or {}) do
        object[property] = value
    end
    object.Parent = parent
    return object
end

local function Corner(object, radius)
    return New("UICorner", {
        CornerRadius = UDim.new(0, radius),
    }, object)
end

local function Stroke(object, color, thickness, transparency)
    return New("UIStroke", {
        Color = color,
        Thickness = thickness or 1,
        Transparency = transparency or 0,
    }, object)
end

local function Tween(object, duration, properties)
    if not object or not object.Parent then
        return nil
    end

    local ok, tween = pcall(function()
        return TweenService:Create(
            object,
            TweenInfo.new(duration, Enum.EasingStyle.Quart, Enum.EasingDirection.Out),
            properties
        )
    end)

    if ok and tween then
        tween:Play()
        return tween
    end

    return nil
end

local function MakeLabel(parent, text, size, position, font, color)
    return New("TextLabel", {
        Size = size,
        Position = position,
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = color or COLORS.White,
        Font = font or Enum.Font.Gotham,
        TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
        BorderSizePixel = 0,
    }, parent)
end

local function IsUnlocked(level)
    return State.Licensed and State.LicensePoints >= level
end

--============================================================
-- 06. GUI ROOT AND PERMANENT STARS
--============================================================

local oldGui = PlayerGui:FindFirstChild("CosmicDemonLocalV11")
if oldGui then
    oldGui:Destroy()
end

local Screen = New("ScreenGui", {
    Name = "CosmicDemonLocalV11",
    ResetOnSpawn = false,
    IgnoreGuiInset = true,
    DisplayOrder = 1000,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, PlayerGui)
State.Screen = Screen

local StarLayer = New("Frame", {
    Name = "PermanentStars",
    Size = UDim2.fromScale(1, 1),
    BackgroundTransparency = 1,
    ClipsDescendants = true,
    ZIndex = 0,
}, Screen)

local RandomGenerator = Random.new()
for i = 1, CONFIG.StarCount do
    local star = New("TextLabel", {
        Size = UDim2.fromOffset(RandomGenerator:NextInteger(3, 6), RandomGenerator:NextInteger(3, 6)),
        Position = UDim2.fromScale(RandomGenerator:NextNumber(), RandomGenerator:NextNumber()),
        BackgroundTransparency = 1,
        Text = i % 4 == 0 and "✦" or "·",
        TextColor3 = i % 5 == 0 and COLORS.Bright or COLORS.White,
        TextTransparency = RandomGenerator:NextNumber(0.25, 0.7),
        Font = Enum.Font.GothamBold,
        TextSize = RandomGenerator:NextInteger(5, 10),
        ZIndex = 0,
    }, StarLayer)

    table.insert(State.Stars, {
        Object = star,
        Offset = RandomGenerator:NextNumber(0, 12),
    })
end

-- Starfield is permanent by design; there is no disable toggle.

--============================================================
-- 07. VISUAL OVERLAYS
--============================================================

local FOVCircle = New("Frame", {
    Name = "FOVCircle",
    Size = UDim2.fromOffset(CONFIG.DefaultCircleSize, CONFIG.DefaultCircleSize),
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    BackgroundTransparency = 1,
    Visible = false,
    ZIndex = 15,
}, Screen)
Corner(FOVCircle, 100)
Stroke(FOVCircle, COLORS.Bright, 1.4, 0.2)
State.FOVCircle = FOVCircle

local Crosshair = New("Frame", {
    Name = "Crosshair",
    Size = UDim2.fromOffset(24, 24),
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    BackgroundTransparency = 1,
    Visible = false,
    ZIndex = 16,
}, Screen)

New("Frame", {
    Size = UDim2.fromOffset(2, 22),
    Position = UDim2.fromOffset(11, 1),
    BackgroundColor3 = COLORS.Bright,
    BorderSizePixel = 0,
}, Crosshair)
New("Frame", {
    Size = UDim2.fromOffset(22, 2),
    Position = UDim2.fromOffset(1, 11),
    BackgroundColor3 = COLORS.Bright,
    BorderSizePixel = 0,
}, Crosshair)
State.Crosshair = Crosshair

--============================================================
-- 08. CHARACTER AND LOCAL MOVEMENT
--============================================================

local function ClearTrail()
    if State.Trail then
        State.Trail:Destroy()
        State.Trail = nil
    end
    for _, attachment in ipairs(State.TrailAttachments) do
        if attachment and attachment.Parent then
            attachment:Destroy()
        end
    end
    table.clear(State.TrailAttachments)
end

local function ApplyTrail(enabled)
    ClearTrail()
    if not enabled then
        return true
    end

    local root = State.Root
    if not root or not root.Parent then
        return false
    end

    local a0 = New("Attachment", {Position = Vector3.new(0, 1, 0)}, root)
    local a1 = New("Attachment", {Position = Vector3.new(0, -1, 0)}, root)
    table.insert(State.TrailAttachments, a0)
    table.insert(State.TrailAttachments, a1)

    State.Trail = New("Trail", {
        Attachment0 = a0,
        Attachment1 = a1,
        Lifetime = 0.35,
        MinLength = 0.05,
        Color = ColorSequence.new(COLORS.Bright, COLORS.DarkRed),
        LightEmission = 0.45,
        FaceCamera = true,
    }, root)
    return true
end

local function ApplySpeed()
    local humanoid = State.Humanoid
    if not humanoid or not humanoid.Parent then
        return false
    end

    if State.Features.speed then
        humanoid.WalkSpeed = State.SpeedValue
    elseif State.OriginalWalkSpeed then
        humanoid.WalkSpeed = State.OriginalWalkSpeed
    end
    return true
end

local function RefreshCharacter(character)
    ClearTrail()
    State.Character = character
    State.Humanoid = nil
    State.Root = nil

    local humanoid = character:WaitForChild("Humanoid", 10)
    local root = character:WaitForChild("HumanoidRootPart", 10)
    if not State.Running or not humanoid or not root then
        return
    end

    State.Humanoid = humanoid
    State.Root = root
    State.OriginalWalkSpeed = humanoid.WalkSpeed
    State.OriginalJumpPower = humanoid.JumpPower
    State.OriginalJumpHeight = humanoid.JumpHeight

    if State.Features.speed then
        ApplySpeed()
    end
    if State.Features.trail then
        ApplyTrail(true)
    end
end

Connect(Player.CharacterAdded, RefreshCharacter)
if Player.Character then
    task.spawn(RefreshCharacter, Player.Character)
end

local function TeleportToSpawn()
    local character = Player.Character
    if not character then
        return false, "PERSONAGEM NÃO ENCONTRADO"
    end

    local spawnPart = Player.RespawnLocation
    if not spawnPart or not spawnPart:IsDescendantOf(workspace) then
        spawnPart = workspace:FindFirstChildWhichIsA("SpawnLocation", true)
    end

    if not spawnPart then
        return false, "NENHUM SPAWNLOCATION ENCONTRADO"
    end

    local root = character:FindFirstChild("HumanoidRootPart")
    if not root then
        return false, "ROOT NÃO ENCONTRADO"
    end

    State.LastPosition = character:GetPivot()

    local destination = spawnPart.CFrame + Vector3.new(0, 4, 0)
    local ok = pcall(function()
        character:PivotTo(destination)
    end)

    if not ok then
        return false, "NÃO FOI POSSÍVEL TELEPORTAR"
    end

    return true, "TELEPORTE LOCAL EXECUTADO"
end

local function ReturnToLastPosition()
    if not State.LastPosition then
        return false, "NENHUMA POSIÇÃO SALVA"
    end

    local character = Player.Character
    if not character then
        return false, "PERSONAGEM NÃO ENCONTRADO"
    end

    local ok = pcall(function()
        character:PivotTo(State.LastPosition)
    end)

    if not ok then
        return false, "NÃO FOI POSSÍVEL RETORNAR"
    end

    return true, "POSIÇÃO ANTERIOR RESTAURADA"
end

local function RestoreMovement()
    local humanoid = State.Humanoid
    if not humanoid or not humanoid.Parent then
        return
    end

    if State.OriginalWalkSpeed then
        humanoid.WalkSpeed = State.OriginalWalkSpeed
    end
    if State.OriginalJumpPower then
        humanoid.JumpPower = State.OriginalJumpPower
    end
    if State.OriginalJumpHeight then
        humanoid.JumpHeight = State.OriginalJumpHeight
    end
end

--============================================================
-- 09. ESP PLAYERS - 2D OUTLINE, OPTIONAL THROUGH-WALL MODE
--============================================================

local function CreatePlayerESP(player)
    if player == Player or State.PlayerESP[player] then
        return
    end

    local holder = New("Frame", {
        Name = "ESP_" .. tostring(player.UserId),
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        Visible = false,
        ZIndex = 30,
    }, Screen)

    local box = New("Frame", {
        Name = "Box",
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        Visible = false,
        ZIndex = 31,
    }, holder)

    local function edge()
        return New("Frame", {
            BackgroundColor3 = COLORS.Bright,
            BorderSizePixel = 0,
            ZIndex = 32,
        }, box)
    end

    local top = edge()
    local bottom = edge()
    local left = edge()
    local right = edge()

    local nameLabel = New("TextLabel", {
        Size = UDim2.fromOffset(180, 18),
        BackgroundTransparency = 1,
        Text = "",
        TextColor3 = COLORS.White,
        TextStrokeTransparency = 0.25,
        Font = Enum.Font.GothamBold,
        TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Center,
        Visible = false,
        ZIndex = 33,
    }, holder)

    local infoLabel = New("TextLabel", {
        Size = UDim2.fromOffset(180, 16),
        BackgroundTransparency = 1,
        Text = "",
        TextColor3 = COLORS.White,
        TextStrokeTransparency = 0.25,
        Font = Enum.Font.Gotham,
        TextSize = 9,
        TextXAlignment = Enum.TextXAlignment.Center,
        Visible = false,
        ZIndex = 33,
    }, holder)

    local healthBack = New("Frame", {
        Size = UDim2.fromOffset(4, 30),
        BackgroundColor3 = COLORS.DarkGray,
        BorderSizePixel = 0,
        Visible = false,
        ZIndex = 33,
    }, holder)

    local healthFill = New("Frame", {
        Size = UDim2.fromScale(1, 1),
        AnchorPoint = Vector2.new(0, 1),
        Position = UDim2.fromScale(0, 1),
        BackgroundColor3 = COLORS.Green,
        BorderSizePixel = 0,
        ZIndex = 34,
    }, healthBack)

    State.PlayerESP[player] = {
        Holder = holder,
        Box = box,
        Top = top,
        Bottom = bottom,
        Left = left,
        Right = right,
        Name = nameLabel,
        Info = infoLabel,
        HealthBack = healthBack,
        HealthFill = healthFill,
    }
end

local function HidePlayerESP(record)
    if not record then
        return
    end
    record.Holder.Visible = false
    record.Box.Visible = false
    record.Name.Visible = false
    record.Info.Visible = false
    record.HealthBack.Visible = false
end

local function RemovePlayerESP(player)
    local record = State.PlayerESP[player]
    if record then
        if record.Holder then
            record.Holder:Destroy()
        end
        State.PlayerESP[player] = nil
    end
end

local function HasAnyESPEnabled()
    local f = State.Features
    return f.espBox or f.espName or f.espDistance
        or f.espHealth
end

local function IsVisibleFromCamera(character, root, camera)
    local origin = camera.CFrame.Position
    local direction = root.Position - origin
    if direction.Magnitude <= 0 then
        return true
    end

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = {Player.Character}
    params.IgnoreWater = true

    local ok, result = pcall(function()
        return workspace:Raycast(origin, direction, params)
    end)

    if not ok or not result then
        return true
    end

    return result.Instance:IsDescendantOf(character)
end

local function UpdateOnePlayerESP(player, record, camera)
    local f = State.Features

    if not player.Parent then
        HidePlayerESP(record)
        return
    end

    if f.espTeamCheck and Player.Team ~= nil and player.Team == Player.Team then
        HidePlayerESP(record)
        return
    end

    local character = player.Character
    if not character then
        HidePlayerESP(record)
        return
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local root = character:FindFirstChild("HumanoidRootPart")
    if not humanoid or not root or humanoid.Health <= 0 then
        HidePlayerESP(record)
        return
    end

    -- When ESP THROUGH WALLS is enabled, skip the visibility raycast.
    -- The 2D ScreenGui overlay is drawn above the 3D world.
    if not f.espWall and not IsVisibleFromCamera(character, root, camera) then
        HidePlayerESP(record)
        return
    end

    local ok, boxCFrame, boxSize = pcall(function()
        return character:GetBoundingBox()
    end)
    if not ok then
        HidePlayerESP(record)
        return
    end

    local minX, minY = math.huge, math.huge
    local maxX, maxY = -math.huge, -math.huge
    local frontCorners = 0

    for x = -1, 1, 2 do
        for y = -1, 1, 2 do
            for z = -1, 1, 2 do
                local worldPoint = boxCFrame:PointToWorldSpace(Vector3.new(
                    boxSize.X * x / 2,
                    boxSize.Y * y / 2,
                    boxSize.Z * z / 2
                ))
                local point = camera:WorldToViewportPoint(worldPoint)
                if point.Z > 0 then
                    frontCorners += 1
                    minX = math.min(minX, point.X)
                    minY = math.min(minY, point.Y)
                    maxX = math.max(maxX, point.X)
                    maxY = math.max(maxY, point.Y)
                end
            end
        end
    end

    local viewport = camera.ViewportSize
    if frontCorners < 2 or maxX < 0 or maxY < 0
        or minX > viewport.X or minY > viewport.Y then
        HidePlayerESP(record)
        return
    end

    minX = math.clamp(minX, 0, viewport.X)
    minY = math.clamp(minY, 0, viewport.Y)
    maxX = math.clamp(maxX, 0, viewport.X)
    maxY = math.clamp(maxY, 0, viewport.Y)

    local width = maxX - minX
    local height = maxY - minY
    if width < 2 or height < 2 then
        HidePlayerESP(record)
        return
    end

    record.Holder.Visible = true
    record.Box.Visible = f.espBox

    record.Box.Position = UDim2.fromOffset(minX, minY)
    record.Box.Size = UDim2.fromOffset(width, height)

    if f.espBox then
        record.Top.Position = UDim2.fromOffset(0, 0)
        record.Top.Size = UDim2.new(1, 0, 0, 1.5)
        record.Bottom.Position = UDim2.new(0, 0, 1, -1.5)
        record.Bottom.Size = UDim2.new(1, 0, 0, 1.5)
        record.Left.Position = UDim2.fromOffset(0, 0)
        record.Left.Size = UDim2.new(0, 1.5, 1, 0)
        record.Right.Position = UDim2.new(1, -1.5, 0, 0)
        record.Right.Size = UDim2.new(0, 1.5, 1, 0)
    end

    record.Name.Visible = f.espName
    if f.espName then
        record.Name.Text = player.DisplayName
        record.Name.Position = UDim2.fromOffset(minX - 40, math.max(0, minY - 19))
        record.Name.Size = UDim2.fromOffset(width + 80, 17)
    end

    local info = {}
    if f.espDistance then
        local localRoot = Player.Character and Player.Character:FindFirstChild("HumanoidRootPart")
        if localRoot then
            local distance = (localRoot.Position - root.Position).Magnitude
            table.insert(info, tostring(math.floor(distance)) .. " studs")
        end
    end
    if f.espHealth then
        table.insert(info, tostring(math.floor(humanoid.Health)) .. " HP")
    end
    record.Info.Visible = #info > 0
    if #info > 0 then
        record.Info.Text = table.concat(info, "  |  ")
        record.Info.Position = UDim2.fromOffset(minX - 40, maxY + 2)
        record.Info.Size = UDim2.fromOffset(width + 80, 16)
    end

    record.HealthBack.Visible = f.espHealth
    if f.espHealth then
        record.HealthBack.Position = UDim2.fromOffset(minX - 6, minY)
        record.HealthBack.Size = UDim2.fromOffset(3, height)
        local ratio = math.clamp(humanoid.Health / math.max(humanoid.MaxHealth, 1), 0, 1)
        record.HealthFill.Size = UDim2.new(1, 0, ratio, 0)
        record.HealthFill.BackgroundColor3 = ratio > 0.5 and COLORS.Green or COLORS.Bright
    end

end

local ClearAimTarget

local function UpdateAllPlayerESP()
    if not HasAnyESPEnabled() then
        for _, record in pairs(State.PlayerESP) do
            HidePlayerESP(record)
        end
        return
    end

    local camera = workspace.CurrentCamera
    if not camera then
        return
    end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= Player then
            if not State.PlayerESP[player] then
                CreatePlayerESP(player)
            end
            local record = State.PlayerESP[player]
            if record then
                UpdateOnePlayerESP(player, record, camera)
            end
        end
    end
end

Connect(Players.PlayerAdded, function(player)
    -- Visual record is created only when ESP is first updated.
end)

Connect(Players.PlayerRemoving, function(player)
    RemovePlayerESP(player)
    if State.AimTarget == player then
        ClearAimTarget("ALVO DESCONECTADO")
    end
end)

--============================================================
-- 10. NOTIFICATIONS
--============================================================

local function Notify(message)
    if not State.Running or not State.Features.notifications then
        return
    end
    if not State.NotificationHolder then
        return
    end

    local item = New("Frame", {
        Size = UDim2.fromOffset(230, 38),
        BackgroundColor3 = COLORS.Panel2,
        BackgroundTransparency = 0.05,
        BorderSizePixel = 0,
        ZIndex = 500,
    }, State.NotificationHolder)
    Corner(item, 6)
    Stroke(item, COLORS.Red, 1)

    New("Frame", {
        Size = UDim2.new(0, 3, 1, -8),
        Position = UDim2.fromOffset(5, 4),
        BackgroundColor3 = COLORS.Bright,
        BorderSizePixel = 0,
        ZIndex = 501,
    }, item)

    local label = MakeLabel(
        item,
        tostring(message),
        UDim2.new(1, -18, 1, 0),
        UDim2.fromOffset(15, 0),
        Enum.Font.GothamBold,
        COLORS.White
    )
    label.TextSize = 9
    label.ZIndex = 502

    item.BackgroundTransparency = 1
    label.TextTransparency = 1
    Tween(item, 0.16, {BackgroundTransparency = 0.05})
    Tween(label, 0.16, {TextTransparency = 0})

    task.delay(2.2, function()
        if item.Parent then
            Tween(item, 0.18, {BackgroundTransparency = 1})
            Tween(label, 0.18, {TextTransparency = 1})
            task.wait(0.2)
            if item.Parent then
                item:Destroy()
            end
        end
    end)
end

--============================================================
-- 10A. AIMBOT / MOUSE 2 TARGET LOCK
--============================================================

local function GetPlayerUnderCursor()
    local camera = workspace.CurrentCamera
    if not camera then
        return nil
    end

    local inset = GuiService:GetGuiInset()
    local mouse = UIS:GetMouseLocation() - inset
    local bestPlayer = nil
    local bestDistance = CONFIG.AimSelectionRadius

    -- If the visual FOV is enabled, use its radius for target selection.
    if State.Features.fovCircle and State.FOVCircle then
        bestDistance = math.max(30, State.FOVCircle.AbsoluteSize.X * 0.5)
    end

    for _, candidate in ipairs(Players:GetPlayers()) do
        if candidate ~= Player and candidate.Parent then
            local sameTeam = State.Features.espTeamCheck
                and Player.Team ~= nil
                and candidate.Team == Player.Team

            if not sameTeam then
                local character = candidate.Character
                local humanoid = character and character:FindFirstChildOfClass("Humanoid")
                local part = character and (character:FindFirstChild("Head")
                    or character:FindFirstChild("HumanoidRootPart"))

                if part and humanoid and humanoid.Health > 0 then
                    local point, onScreen = camera:WorldToViewportPoint(part.Position)
                    if onScreen and point.Z > 0 then
                        local distance = (
                            Vector2.new(point.X, point.Y) - mouse
                        ).Magnitude

                        if distance < bestDistance then
                            bestDistance = distance
                            bestPlayer = candidate
                        end
                    end
                end
            end
        end
    end

    return bestPlayer
end

ClearAimTarget = function(message)
    State.AimTarget = nil
    if message then
        Notify(message)
    end
end

local function ToggleAimBot()
    if not State.Features.aimbot then
        return
    end

    -- M2 alternates between locking and releasing.
    if State.AimTarget then
        ClearAimTarget("AIMBOT DESATIVADO")
        return
    end

    local target = GetPlayerUnderCursor()
    if not target then
        Notify("APONTE PARA UM JOGADOR E PRESSIONE M2")
        return
    end

    State.AimTarget = target
    Notify("AIMBOT: " .. target.DisplayName)
end

local function UpdateAimBot(deltaTime)
    if not State.Features.aimbot or not State.AimTarget then
        return
    end

    local target = State.AimTarget
    if not target.Parent then
        ClearAimTarget("ALVO DESCONECTADO")
        return
    end

    local character = target.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local part = character and (character:FindFirstChild("Head")
        or character:FindFirstChild("HumanoidRootPart"))

    if not part or not humanoid or humanoid.Health <= 0 then
        ClearAimTarget("ALVO INDISPONÍVEL")
        return
    end

    local camera = workspace.CurrentCamera
    if not camera then
        return
    end

    local origin = camera.CFrame.Position
    local desired = CFrame.lookAt(origin, part.Position)
    local alpha = math.clamp(deltaTime * CONFIG.AimSmoothness, 0, 1)

    camera.CFrame = camera.CFrame:Lerp(desired, alpha)
end

--============================================================
-- 10B. HIDE GAME UIS (PRESERVE COSMIC DEMON)
--============================================================

local CORE_GUI_TYPES = {
    Enum.CoreGuiType.Backpack,
    Enum.CoreGuiType.Health,
    Enum.CoreGuiType.PlayerList,
    Enum.CoreGuiType.Chat,
    Enum.CoreGuiType.EmotesMenu,
}

local function HideOneGameGui(gui)
    if not gui or gui == Screen or not gui:IsA("ScreenGui") then
        return
    end

    if State.HiddenScreenGuis[gui] == nil then
        State.HiddenScreenGuis[gui] = gui.Enabled
    end

    gui.Enabled = false
end

local function SetGameUIsHidden(enabled)
    if enabled then
        for _, gui in ipairs(PlayerGui:GetChildren()) do
            HideOneGameGui(gui)
        end

        for _, coreType in ipairs(CORE_GUI_TYPES) do
            if State.CoreGuiStates[coreType] == nil then
                local ok, wasEnabled = pcall(function()
                    return StarterGui:GetCoreGuiEnabled(coreType)
                end)
                if ok then
                    State.CoreGuiStates[coreType] = wasEnabled
                end
            end

            pcall(function()
                StarterGui:SetCoreGuiEnabled(coreType, false)
            end)
        end
    else
        for gui, wasEnabled in pairs(State.HiddenScreenGuis) do
            if gui and gui.Parent then
                gui.Enabled = wasEnabled
            end
        end
        table.clear(State.HiddenScreenGuis)

        for coreType, wasEnabled in pairs(State.CoreGuiStates) do
            pcall(function()
                StarterGui:SetCoreGuiEnabled(coreType, wasEnabled)
            end)
        end
        table.clear(State.CoreGuiStates)
    end
end

-- Also hide game ScreenGuis that are added while HIDE UIS is enabled.
State.HideGuiConnection = Connect(PlayerGui.ChildAdded, function(gui)
    if State.Features.hideUIs then
        task.defer(function()
            if State.Running and State.Features.hideUIs then
                HideOneGameGui(gui)
            end
        end)
    end
end)

--============================================================
-- 11. FEATURE ACTIONS
--============================================================

local function ApplyFeature(id, enabled)
    if id == "espBox" or id == "espName" or id == "espDistance"
        or id == "espHealth" or id == "espWall" or id == "espTeamCheck" then
        UpdateAllPlayerESP()
        return true
    end

    if id == "aimbot" then
        if not enabled then
            ClearAimTarget("AIMBOT DESATIVADO")
        else
            Notify("AIMBOT ATIVO: M2 PARA TRAVAR / SOLTAR")
        end
        return true
    end

    if id == "hideUIs" then
        SetGameUIsHidden(enabled)
        return true
    end

    if id == "fovCircle" then
        FOVCircle.Visible = enabled
        return true
    end

    if id == "crosshair" then
        Crosshair.Visible = enabled
        return true
    end

    if id == "speed" then
        return ApplySpeed()
    end

    if id == "trail" then
        return ApplyTrail(enabled)
    end

    if id == "practiceMode" then
        Notify(enabled and "MODO DE TREINO ATIVADO" or "MODO DE TREINO DESATIVADO")
        return true
    end

    if id == "compact" and State.Main then
        local width = enabled and CONFIG.CompactWidth or CONFIG.Width
        local height = enabled and CONFIG.CompactHeight or CONFIG.Height
        Tween(State.Main, 0.2, {Size = UDim2.fromOffset(width, height)})
        return true
    end

    return true
end

--============================================================
-- 12. UI BUILDERS
--============================================================

local function CreateSectionLabel(parent, text)
    local label = MakeLabel(
        parent,
        text,
        UDim2.new(1, -8, 0, 22),
        UDim2.fromOffset(0, 0),
        Enum.Font.GothamBold,
        COLORS.Bright
    )
    label.TextSize = 9
    return label
end

local function CreateActionButton(parent, text, callback)
    local button = New("TextButton", {
        Size = UDim2.new(1, -8, 0, 36),
        BackgroundColor3 = COLORS.Panel2,
        Text = text,
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBold,
        TextSize = 9,
        AutoButtonColor = false,
    }, parent)
    Corner(button, 6)
    Stroke(button, COLORS.DarkRed, 0.8)
    Connect(button.MouseEnter, function()
        Tween(button, 0.12, {BackgroundColor3 = COLORS.DarkRed})
    end)
    Connect(button.MouseLeave, function()
        Tween(button, 0.12, {BackgroundColor3 = COLORS.Panel2})
    end)
    Connect(button.Activated, callback)
    return button
end

local function CreateToggleRow(parent, feature)
    local row = New("Frame", {
        Size = UDim2.new(1, -8, 0, 45),
        BackgroundColor3 = COLORS.Background,
        BorderSizePixel = 0,
    }, parent)
    Corner(row, 6)
    local rowStroke = Stroke(row, COLORS.DarkGray, 0.7)

    local title = MakeLabel(
        row,
        feature.Name,
        UDim2.new(1, -85, 0, 20),
        UDim2.fromOffset(10, 3),
        Enum.Font.GothamBold,
        COLORS.White
    )
    title.TextSize = 9

    local description = MakeLabel(
        row,
        feature.Description,
        UDim2.new(1, -85, 0, 15),
        UDim2.fromOffset(10, 25),
        Enum.Font.Gotham,
        COLORS.Gray
    )
    description.TextSize = 8

    local unlocked = IsUnlocked(feature.Level)
    local toggle = New("TextButton", {
        Size = UDim2.fromOffset(42, 21),
        Position = UDim2.new(1, -52, 0.5, -10),
        BackgroundColor3 = COLORS.Panel2,
        Text = unlocked and "" or "LOCK",
        TextColor3 = COLORS.Bright,
        Font = Enum.Font.GothamBold,
        TextSize = 7,
        AutoButtonColor = false,
    }, row)
    Corner(toggle, 20)

    local knob = New("Frame", {
        Size = UDim2.fromOffset(13, 13),
        Position = UDim2.fromOffset(4, 4),
        BackgroundColor3 = COLORS.White,
        BorderSizePixel = 0,
    }, toggle)
    Corner(knob, 20)

    local function refresh()
        if not unlocked then
            toggle.Text = "LOCK"
            knob.Visible = false
            title.TextColor3 = COLORS.Gray
            rowStroke.Color = COLORS.DarkGray
            return
        end

        local active = State.Features[feature.Id]
        toggle.Text = ""
        knob.Visible = true

        Tween(toggle, 0.12, {
            BackgroundColor3 = active and COLORS.Red or COLORS.Panel2,
        })
        Tween(knob, 0.12, {
            Position = active and UDim2.fromOffset(25, 4) or UDim2.fromOffset(4, 4),
        })

        title.TextColor3 = active and COLORS.White or COLORS.Gray
        rowStroke.Color = active and COLORS.Bright or COLORS.DarkGray
    end

    refresh()

    Connect(toggle.Activated, function()
        if not unlocked then
            Notify("LICENÇA SUPERIOR NECESSÁRIA")
            return
        end

        local oldValue = State.Features[feature.Id]
        local newValue = not oldValue
        State.Features[feature.Id] = newValue

        local success, result = pcall(ApplyFeature, feature.Id, newValue)
        if not success or result == false then
            State.Features[feature.Id] = oldValue
        else
            Notify(feature.Name .. (newValue and " ATIVADO" or " DESATIVADO"))
        end

        refresh()
    end)

    return row
end

--============================================================
-- 13. MAIN PANEL
--============================================================

local function CreateMain()
    local main = New("Frame", {
        Name = "MainPanel",
        Size = UDim2.fromOffset(CONFIG.Width, CONFIG.Height),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        BackgroundColor3 = COLORS.Background,
        BorderSizePixel = 0,
        ClipsDescendants = true,
        ZIndex = 10,
    }, Screen)
    State.Main = main
    Corner(main, 10)
    State.MainStroke = Stroke(main, COLORS.Red, 1.5)
    State.MainScale = New("UIScale", {Scale = 1}, main)

    local header = New("Frame", {
        Size = UDim2.new(1, 0, 0, 54),
        BackgroundColor3 = COLORS.Panel,
        BorderSizePixel = 0,
        ZIndex = 11,
    }, main)
    Corner(header, 9)

    local brand = MakeLabel(
        header,
        "COSMIC",
        UDim2.fromOffset(220, 29),
        UDim2.fromOffset(16, 2),
        Enum.Font.SciFi,
        COLORS.White
    )
    brand.TextSize = 22

    local sub = MakeLabel(
        header,
        "DEMON EDITION  /  BLACK STAR",
        UDim2.fromOffset(260, 14),
        UDim2.fromOffset(18, 32),
        Enum.Font.GothamBold,
        COLORS.Bright
    )
    sub.TextSize = 8

    State.LicenseLabel = MakeLabel(
        header,
        "LICENSE ACTIVE",
        UDim2.fromOffset(160, 20),
        UDim2.new(1, -205, 0, 17),
        Enum.Font.Code,
        COLORS.Gray
    )
    State.LicenseLabel.TextSize = 8
    State.LicenseLabel.TextXAlignment = Enum.TextXAlignment.Right

    local close = New("TextButton", {
        Size = UDim2.fromOffset(30, 30),
        Position = UDim2.new(1, -38, 0, 12),
        BackgroundColor3 = COLORS.DarkRed,
        Text = "×",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBlack,
        TextSize = 20,
        AutoButtonColor = false,
        ZIndex = 13,
    }, header)
    Corner(close, 6)

    Connect(close.Activated, function()
        main.Visible = false
        State.MenuOpen = false
    end)

    -- Sidebar
    local sidebar = New("Frame", {
        Size = UDim2.new(0, 145, 1, -62),
        Position = UDim2.fromOffset(7, 58),
        BackgroundColor3 = COLORS.Panel,
        BorderSizePixel = 0,
        ZIndex = 12,
    }, main)
    Corner(sidebar, 7)
    Stroke(sidebar, COLORS.DarkRed, 0.8)

    New("UIPadding", {
        PaddingTop = UDim.new(0, 9),
        PaddingLeft = UDim.new(0, 6),
        PaddingRight = UDim.new(0, 6),
    }, sidebar)

    New("UIListLayout", {
        Padding = UDim.new(0, 6),
        SortOrder = Enum.SortOrder.LayoutOrder,
    }, sidebar)

    -- Content area
    local content = New("Frame", {
        Size = UDim2.new(1, -165, 1, -62),
        Position = UDim2.fromOffset(158, 58),
        BackgroundTransparency = 1,
        ZIndex = 12,
    }, main)

    local pageTitle = MakeLabel(
        content,
        "VISUAIS",
        UDim2.new(1, -8, 0, 25),
        UDim2.fromOffset(5, 0),
        Enum.Font.SciFi,
        COLORS.White
    )
    pageTitle.TextSize = 17

    local pageSubtitle = MakeLabel(
        content,
        "CONTROL CENTER / LOCAL EDITION",
        UDim2.new(1, -8, 0, 13),
        UDim2.fromOffset(6, 25),
        Enum.Font.Gotham,
        COLORS.Gray
    )
    pageSubtitle.TextSize = 7

    -- Notification stack
    local notificationHolder = New("Frame", {
        Size = UDim2.fromOffset(245, 190),
        Position = UDim2.new(1, -255, 0, 62),
        BackgroundTransparency = 1,
        ZIndex = 500,
    }, Screen)
    State.NotificationHolder = notificationHolder

    New("UIListLayout", {
        Padding = UDim.new(0, 5),
        HorizontalAlignment = Enum.HorizontalAlignment.Right,
        SortOrder = Enum.SortOrder.LayoutOrder,
    }, notificationHolder)

    -- Pages with internal mouse-wheel scrolling
    local function createPage(name)
        local page = New("ScrollingFrame", {
            Name = "Page_" .. name,
            Size = UDim2.new(1, -4, 1, -44),
            Position = UDim2.fromOffset(0, 41),
            BackgroundColor3 = COLORS.Panel,
            BackgroundTransparency = 0.04,
            BorderSizePixel = 0,
            ScrollBarThickness = 3,
            ScrollBarImageColor3 = COLORS.Red,
            CanvasSize = UDim2.new(0, 0, 0, 0),
            AutomaticCanvasSize = Enum.AutomaticSize.Y,
            ScrollingDirection = Enum.ScrollingDirection.Y,
            Active = true,
            Visible = false,
            ClipsDescendants = true,
            ZIndex = 14,
        }, content)
        Corner(page, 7)
        Stroke(page, COLORS.DarkRed, 0.7)
        New("UIPadding", {
            PaddingTop = UDim.new(0, 7),
            PaddingBottom = UDim.new(0, 8),
            PaddingLeft = UDim.new(0, 7),
            PaddingRight = UDim.new(0, 7),
        }, page)
        New("UIListLayout", {
            Padding = UDim.new(0, 5),
            SortOrder = Enum.SortOrder.LayoutOrder,
        }, page)
        State.Pages[name] = page
        return page
    end

    createPage("AUXILIO")
    createPage("VISUAIS")
    createPage("MOVIMENTO")
    createPage("COMBATE")
    createPage("CONFIGURAÇÕES")

    -- Feature data: AUXILIO is the first catalog.
    local categories = {
        AUXILIO = {
            {Id="aimbot", Name="AIMBOT", Description="M2: trava no jogador sob o cursor; M2 novamente solta", Level=25},
            {Id="fovCircle", Name="FOV CIRCLE", Description="Círculo para seleção visual do alvo", Level=10},
        },
        VISUAIS = {
            {Id="espBox", Name="ESP BOX PLAYERS", Description="Caixa 2D formada somente pelas quatro bordas", Level=10},
            {Id="espName", Name="ESP NAME", Description="Nome dos jogadores", Level=10},
            {Id="espDistance", Name="ESP DISTANCE", Description="Distância em studs", Level=10},
            {Id="espHealth", Name="ESP HEALTH", Description="Vida dos jogadores", Level=10},
            {Id="espWall", Name="ESP THROUGH WALLS", Description="Mantém o ESP visível atrás de paredes", Level=25},
            {Id="espTeamCheck", Name="FILTRO DE EQUIPE", Description="Oculta jogadores do seu time", Level=25},
            {Id="crosshair", Name="CROSSHAIR", Description="Mira visual central", Level=10},
        },
        MOVIMENTO = {
            {Id="speed", Name="SPEED LOCAL", Description="WalkSpeed local; servidor pode corrigir", Level=25},
            {Id="trail", Name="TRILHA VISUAL", Description="Efeito cosmético no personagem", Level=25},
        },
        COMBATE = {
            {Id="practiceMode", Name="MODO DE TREINO", Description="Ativa o modo de prática local", Level=40},
        },
        ["CONFIGURAÇÕES"] = {
            {Id="notifications", Name="NOTIFICAÇÕES", Description="Avisos do painel", Level=10},
            {Id="hideUIs", Name="HIDE UIS", Description="Esconde as interfaces do jogo, mantendo o COSMIC", Level=10},
            {Id="animatedBorder", Name="BORDA ANIMADA", Description="Contorno animado", Level=10},
            {Id="transitions", Name="TRANSIÇÕES", Description="Animações entre catálogos", Level=10},
            {Id="compact", Name="MODO COMPACTO", Description="Reduz o tamanho da janela", Level=10},
        },
    }

    for category, features in pairs(categories) do
        local page = State.Pages[category]
        for _, feature in ipairs(features) do
            CreateToggleRow(page, feature)
        end
    end

    -- Movement page controls
    local movementPage = State.Pages.MOVIMENTO
    CreateSectionLabel(movementPage, "CONTROLE DE VELOCIDADE")

    State.SpeedLabel = MakeLabel(
        movementPage,
        "SPEED: " .. State.SpeedValue,
        UDim2.new(1, -8, 0, 24),
        UDim2.fromOffset(0, 0),
        Enum.Font.Code,
        COLORS.Bright
    )
    State.SpeedLabel.TextSize = 10

    local speedControls = New("Frame", {
        Size = UDim2.new(1, -8, 0, 34),
        BackgroundTransparency = 1,
    }, movementPage)

    local speedDown = New("TextButton", {
        Size = UDim2.fromOffset(65, 28),
        BackgroundColor3 = COLORS.Panel2,
        Text = "−",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBold,
        TextSize = 18,
    }, speedControls)
    Corner(speedDown, 5)

    local speedUp = New("TextButton", {
        Size = UDim2.fromOffset(65, 28),
        Position = UDim2.fromOffset(73, 0),
        BackgroundColor3 = COLORS.DarkRed,
        Text = "+",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBold,
        TextSize = 18,
    }, speedControls)
    Corner(speedUp, 5)

    local function setSpeed(value)
        State.SpeedValue = math.clamp(value, CONFIG.MinSpeed, CONFIG.MaxSpeed)
        State.SpeedLabel.Text = "SPEED: " .. State.SpeedValue
        if State.Features.speed then
            ApplySpeed()
        end
    end

    Connect(speedDown.Activated, function()
        setSpeed(State.SpeedValue - 2)
    end)
    Connect(speedUp.Activated, function()
        setSpeed(State.SpeedValue + 2)
    end)

    CreateSectionLabel(movementPage, "TELEPORTE LOCAL")

    CreateActionButton(movementPage, "IR PARA O SPAWN", function()
        local ok, message = TeleportToSpawn()
        Notify(message)
    end)

    CreateActionButton(movementPage, "VOLTAR À POSIÇÃO ANTERIOR", function()
        local ok, message = ReturnToLastPosition()
        Notify(message)
    end)

    local teleportNote = MakeLabel(
        movementPage,
        "Requer SpawnLocation. O servidor pode corrigir teleporte local.",
        UDim2.new(1, -8, 0, 26),
        UDim2.fromOffset(0, 0),
        Enum.Font.Gotham,
        COLORS.Gray
    )
    teleportNote.TextSize = 8

    -- Combat controls
    local combatPage = State.Pages.COMBATE
    CreateSectionLabel(combatPage, "CONTADOR DE COMBO")

    State.ComboLabel = MakeLabel(
        combatPage,
        "COMBO: 0",
        UDim2.new(1, -8, 0, 28),
        UDim2.fromOffset(0, 0),
        Enum.Font.SciFi,
        COLORS.Bright
    )
    State.ComboLabel.TextSize = 16

    CreateActionButton(combatPage, "REGISTRAR COMBO", function()
        State.Combo += 1
        State.ComboLabel.Text = "COMBO: " .. State.Combo
    end)

    CreateActionButton(combatPage, "RESETAR COMBO", function()
        State.Combo = 0
        State.ComboLabel.Text = "COMBO: 0"
    end)

    CreateSectionLabel(combatPage, "NPCS DO SEU JOGO")

    local npcCountLabel = MakeLabel(
        combatPage,
        "NPCS MARCADOS: 0",
        UDim2.new(1, -8, 0, 22),
        UDim2.fromOffset(0, 0),
        Enum.Font.Code,
        COLORS.Gray
    )
    npcCountLabel.TextSize = 8

    CreateActionButton(combatPage, "ATUALIZAR CONTAGEM DE NPCS", function()
        local count = 0
        for _, object in ipairs(CollectionService:GetTagged("MCPracticeTarget")) do
            if object:IsA("Model") and object:IsDescendantOf(workspace) then
                count += 1
            end
        end
        npcCountLabel.Text = "NPCS MARCADOS: " .. count
        Notify("CONTAGEM ATUALIZADA")
    end)

    -- Settings controls
    local settingsPage = State.Pages["CONFIGURAÇÕES"]
    CreateSectionLabel(settingsPage, "ATALHO DO MENU")

    local keyButton = CreateActionButton(settingsPage, "TECLA: " .. State.MenuKey.Name, function()
        State.WaitingForKey = true
        Notify("PRESSIONE UMA TECLA NOVA / ESC PARA CANCELAR")
    end)

    CreateSectionLabel(settingsPage, "FOV CIRCLE")
    local circleLabel = MakeLabel(
        settingsPage,
        "TAMANHO: " .. CONFIG.DefaultCircleSize,
        UDim2.new(1, -8, 0, 22),
        UDim2.fromOffset(0, 0),
        Enum.Font.Code,
        COLORS.Gray
    )
    circleLabel.TextSize = 8

    local circleControls = New("Frame", {
        Size = UDim2.new(1, -8, 0, 32),
        BackgroundTransparency = 1,
    }, settingsPage)

    local circleDown = New("TextButton", {
        Size = UDim2.fromOffset(65, 27),
        BackgroundColor3 = COLORS.Panel2,
        Text = "−",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBold,
        TextSize = 18,
    }, circleControls)
    Corner(circleDown, 5)

    local circleUp = New("TextButton", {
        Size = UDim2.fromOffset(65, 27),
        Position = UDim2.fromOffset(73, 0),
        BackgroundColor3 = COLORS.DarkRed,
        Text = "+",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBold,
        TextSize = 18,
    }, circleControls)
    Corner(circleUp, 5)

    local function setCircle(value)
        value = math.clamp(value, 100, 500)
        FOVCircle.Size = UDim2.fromOffset(value, value)
        circleLabel.Text = "TAMANHO: " .. value
    end

    Connect(circleDown.Activated, function()
        setCircle(FOVCircle.AbsoluteSize.X - 20)
    end)
    Connect(circleUp.Activated, function()
        setCircle(FOVCircle.AbsoluteSize.X + 20)
    end)

    CreateSectionLabel(settingsPage, "LICENÇA")
    local licenseInfo = MakeLabel(
        settingsPage,
        "LICENÇA: " .. State.LicenseType .. " / " .. State.LicensePoints .. " PONTOS",
        UDim2.new(1, -8, 0, 22),
        UDim2.fromOffset(0, 0),
        Enum.Font.Code,
        COLORS.Green
    )
    licenseInfo.TextSize = 8

    CreateSectionLabel(settingsPage, "SESSÃO")
    CreateActionButton(settingsPage, "ENCERRAR SESSÃO", function()
        local modal = New("Frame", {
            Size = UDim2.fromOffset(280, 116),
            AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.fromScale(0.5, 0.5),
            BackgroundColor3 = COLORS.Panel,
            ZIndex = 100,
        }, main)
        Corner(modal, 8)
        Stroke(modal, COLORS.Bright, 1)

        local question = MakeLabel(
            modal,
            "DESEJA ENCERRAR A SESSÃO?",
            UDim2.new(1, -20, 0, 40),
            UDim2.fromOffset(10, 5),
            Enum.Font.GothamBold,
            COLORS.White
        )
        question.TextSize = 10
        question.TextXAlignment = Enum.TextXAlignment.Center
        question.ZIndex = 101

        local yes = New("TextButton", {
            Size = UDim2.fromOffset(112, 31),
            Position = UDim2.fromOffset(17, 70),
            BackgroundColor3 = COLORS.DarkRed,
            Text = "CONFIRMAR",
            TextColor3 = COLORS.White,
            Font = Enum.Font.GothamBold,
            TextSize = 9,
            ZIndex = 102,
        }, modal)
        Corner(yes, 5)

        local no = New("TextButton", {
            Size = UDim2.fromOffset(112, 31),
            Position = UDim2.fromOffset(151, 70),
            BackgroundColor3 = COLORS.Panel2,
            Text = "CANCELAR",
            TextColor3 = COLORS.White,
            Font = Enum.Font.GothamBold,
            TextSize = 9,
            ZIndex = 102,
        }, modal)
        Corner(no, 5)

        Connect(no.Activated, function()
            if modal.Parent then modal:Destroy() end
        end)
        Connect(yes.Activated, function()
            if modal.Parent then modal:Destroy() end
            if State.Shutdown then State.Shutdown() end
        end)
    end)

    -- Sidebar navigation
    local tabs = {
        {Name="AUXILIO", Icon="◎"},
        {Name="VISUAIS", Icon="◈"},
        {Name="MOVIMENTO", Icon="↗"},
        {Name="COMBATE", Icon="✦"},
        {Name="CONFIGURAÇÕES", Icon="⚙"},
    }

    local function selectTab(name)
        local nextPage = State.Pages[name]
        if not nextPage then return end

        for pageName, page in pairs(State.Pages) do
            if pageName ~= name then
                page.Visible = false
            end
        end

        State.SelectedTab = name
        pageTitle.Text = name

        for tabName, button in pairs(State.TabButtons) do
            local active = tabName == name
            Tween(button, 0.13, {
                BackgroundColor3 = active and COLORS.DarkRed or COLORS.Panel2,
            })
            button.TextColor3 = active and COLORS.White or COLORS.Gray
        end

        nextPage.Visible = true
        if State.Features.transitions then
            nextPage.Position = UDim2.fromOffset(7, 41)
            Tween(nextPage, 0.16, {Position = UDim2.fromOffset(0, 41)})
        else
            nextPage.Position = UDim2.fromOffset(0, 41)
        end
    end

    for index, tab in ipairs(tabs) do
        local button = New("TextButton", {
            Size = UDim2.new(1, -4, 0, 37),
            BackgroundColor3 = index == 1 and COLORS.DarkRed or COLORS.Panel2,
            Text = tab.Icon .. "  " .. tab.Name,
            TextColor3 = index == 1 and COLORS.White or COLORS.Gray,
            Font = Enum.Font.GothamBold,
            TextSize = 8,
            LayoutOrder = index,
            AutoButtonColor = false,
        }, sidebar)
        Corner(button, 5)
        State.TabButtons[tab.Name] = button
        Connect(button.Activated, function()
            selectTab(tab.Name)
        end)
    end

    -- Drag main window by header; floating control is separate.
    local dragging = false
    local dragStart
    local startPosition

    Connect(header.InputBegan, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPosition = main.Position
        end
    end)

    Connect(UIS.InputChanged, function(input)
        if not dragging then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            local delta = input.Position - dragStart
            main.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end)

    Connect(UIS.InputEnded, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    selectTab("AUXILIO")
    main.Visible = true
end

--============================================================
-- 14. FLOATING BUTTON - OUTSIDE THE MENU
--============================================================

local function CreateFloatingButton()
    local floating = New("TextButton", {
        Name = "FloatingDemonButton",
        Size = UDim2.fromOffset(70, 70),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.new(1, -55, 0.72, 0),
        BackgroundColor3 = COLORS.Background,
        Text = "",
        AutoButtonColor = false,
        BorderSizePixel = 0,
        ZIndex = 200,
    }, Screen)

    State.Floating = floating
    Corner(floating, 100)
    Stroke(floating, COLORS.Bright, 2)

    local inner = New("Frame", {
        Size = UDim2.new(1, -8, 1, -8),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        BackgroundColor3 = Color3.fromRGB(36, 6, 15),
        BorderSizePixel = 0,
        ZIndex = 201,
    }, floating)
    Corner(inner, 100)
    Stroke(inner, COLORS.Red, 1)

    -- The emoji is centered in the middle of the floating button.
    local emoji = New("TextLabel", {
        Size = UDim2.fromScale(1, 1),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        BackgroundTransparency = 1,
        Text = "👺",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBlack,
        TextSize = 38,
        TextXAlignment = Enum.TextXAlignment.Center,
        TextYAlignment = Enum.TextYAlignment.Center,
        ZIndex = 202,
    }, inner)

    -- Independent drag. A short click toggles the menu.
    local dragging = false
    local moved = false
    local dragInputType = nil
    local dragStart = nil
    local startPosition = nil

    Connect(floating.InputBegan, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            moved = false
            dragInputType = input.UserInputType
            dragStart = input.Position
            startPosition = floating.Position
        end
    end)

    Connect(UIS.InputChanged, function(input)
        if not dragging then return end
        local isMove = input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        if not isMove then return end

        local delta = input.Position - dragStart
        if delta.Magnitude > 5 then moved = true end

        floating.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end)

    Connect(UIS.InputEnded, function(input)
        if not dragging or input.UserInputType ~= dragInputType then
            return
        end

        dragging = false

        if moved then
            -- Clamp the button to the visible screen after dragging.
            local camera = workspace.CurrentCamera
            if camera then
                local viewport = camera.ViewportSize
                local absolute = floating.AbsolutePosition
                local size = floating.AbsoluteSize
                local x = math.clamp(absolute.X, size.X / 2, viewport.X - size.X / 2)
                local y = math.clamp(absolute.Y, size.Y / 2, viewport.Y - size.Y / 2)
                floating.Position = UDim2.fromOffset(x, y)
            end
        else
            State.MenuOpen = not State.MenuOpen
            if State.Main then
                State.Main.Visible = State.MenuOpen
            end
        end

        moved = false
        dragInputType = nil
    end)

    Connect(floating.MouseEnter, function()
        Tween(floating, 0.12, {BackgroundColor3 = COLORS.DarkRed})
    end)
    Connect(floating.MouseLeave, function()
        Tween(floating, 0.12, {BackgroundColor3 = COLORS.Background})
    end)
end

--============================================================
-- 15. HOTKEY AND KEY CAPTURE
--============================================================

Connect(UIS.InputBegan, function(input, processed)
    if State.WaitingForKey then
        if input.UserInputType == Enum.UserInputType.Keyboard then
            if input.KeyCode == Enum.KeyCode.Escape then
                State.WaitingForKey = false
                Notify("ALTERAÇÃO DE TECLA CANCELADA")
                return
            end

            State.MenuKey = input.KeyCode
            State.WaitingForKey = false
            Notify("ATALHO: " .. input.KeyCode.Name)

            if State.Pages["CONFIGURAÇÕES"] then
                for _, object in ipairs(State.Pages["CONFIGURAÇÕES"]:GetDescendants()) do
                    if object:IsA("TextButton") and string.find(object.Text, "TECLA:") then
                        object.Text = "TECLA: " .. State.MenuKey.Name
                    end
                end
            end
        end
        return
    end

    if input.UserInputType == Enum.UserInputType.MouseButton2
        and State.Features.aimbot
        and not UIS:GetFocusedTextBox() then
        ToggleAimBot()
        return
    end

    if processed then return end

    if input.KeyCode == State.MenuKey and State.Main then
        State.MenuOpen = not State.MenuOpen
        State.Main.Visible = State.MenuOpen
    end
end)

--============================================================
-- 16. RENDER / PERFORMANCE
--============================================================

Connect(RunService.RenderStepped, function(deltaTime)
    if not State.Running then return end

    UpdateAimBot(deltaTime)

    local now = os.clock()

    if now - State.LastStarUpdate >= CONFIG.StarRate then
        State.LastStarUpdate = now
        for _, data in ipairs(State.Stars) do
            local star = data.Object
            if star and star.Parent then
                star.TextTransparency = 0.2 + math.abs(math.sin(now * 1.3 + data.Offset)) * 0.58
            end
        end
    end

    if now - State.LastESPUpdate >= CONFIG.ESPRate then
        State.LastESPUpdate = now
        UpdateAllPlayerESP()
    end

    if State.MainStroke and State.Features.animatedBorder then
        local pulse = (math.sin(now * 1.5) + 1) / 2
        State.MainStroke.Color = Color3.fromRGB(
            145 + pulse * 100,
            10,
            28 + pulse * 32
        )
    end
end)

--============================================================
-- 17. SHUTDOWN
--============================================================

local function Shutdown()
    if not State.Running then return end
    State.Running = false

    RestoreMovement()
    ClearTrail()
    ClearAimTarget(nil)
    SetGameUIsHidden(false)

    if State.OriginalCamera and State.OriginalCamera.Parent
        and State.OriginalCameraFOV then
        State.OriginalCamera.FieldOfView = State.OriginalCameraFOV
    end

    for player, record in pairs(State.PlayerESP) do
        if record and record.Holder then
            record.Holder:Destroy()
        end
        State.PlayerESP[player] = nil
    end

    for _, connection in ipairs(State.Connections) do
        if connection and connection.Connected then
            connection:Disconnect()
        end
    end
    table.clear(State.Connections)

    if Screen then
        Screen:Destroy()
    end

    State.Licensed = false
end

State.Shutdown = Shutdown

--============================================================
-- 18. LICENSE SCREEN
--============================================================

local function CreateLicenseScreen()
    local frame = New("Frame", {
        Name = "LicenseScreen",
        Size = UDim2.fromScale(1, 1),
        BackgroundColor3 = COLORS.Background,
        BorderSizePixel = 0,
        ZIndex = 300,
    }, Screen)

    local card = New("Frame", {
        Size = UDim2.fromOffset(380, 260),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        BackgroundColor3 = COLORS.Panel,
        BorderSizePixel = 0,
        ZIndex = 301,
    }, frame)
    Corner(card, 10)
    Stroke(card, COLORS.Bright, 1.5)

    local title = MakeLabel(
        card,
        "COSMIC DEMON",
        UDim2.new(1, -30, 0, 42),
        UDim2.fromOffset(15, 12),
        Enum.Font.SciFi,
        COLORS.White
    )
    title.TextSize = 24
    title.TextXAlignment = Enum.TextXAlignment.Center

    local subtitle = MakeLabel(
        card,
        "BLACK STAR LICENSE SYSTEM",
        UDim2.new(1, -30, 0, 20),
        UDim2.fromOffset(15, 53),
        Enum.Font.GothamBold,
        COLORS.Bright
    )
    subtitle.TextSize = 9
    subtitle.TextXAlignment = Enum.TextXAlignment.Center

    local input = New("TextBox", {
        Size = UDim2.new(1, -40, 0, 43),
        Position = UDim2.fromOffset(20, 93),
        BackgroundColor3 = COLORS.Background,
        Text = "",
        PlaceholderText = "INSIRA SUA KEY",
        PlaceholderColor3 = COLORS.Gray,
        TextColor3 = COLORS.White,
        Font = Enum.Font.Code,
        TextSize = 12,
        ClearTextOnFocus = false,
        ZIndex = 302,
    }, card)
    Corner(input, 6)
    Stroke(input, COLORS.Red, 1)

    local errorLabel = MakeLabel(
        card,
        "",
        UDim2.new(1, -30, 0, 20),
        UDim2.fromOffset(15, 139),
        Enum.Font.Gotham,
        COLORS.Bright
    )
    errorLabel.TextSize = 9
    errorLabel.TextXAlignment = Enum.TextXAlignment.Center

    local activate = New("TextButton", {
        Size = UDim2.new(1, -40, 0, 43),
        Position = UDim2.fromOffset(20, 172),
        BackgroundColor3 = COLORS.DarkRed,
        Text = "ATIVAR LICENÇA",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBlack,
        TextSize = 10,
        AutoButtonColor = false,
        ZIndex = 302,
    }, card)
    Corner(activate, 6)
    Stroke(activate, COLORS.Red, 0.8)

    local activating = false
    local function activateLicense()
        if activating or State.Licensed then return end
        activating = true

        local entered = string.upper(string.gsub(input.Text, "%s+", ""))
        local points, expiration, category

        if entered == MASTER_KEY then
            if State.UsedKeys[entered] then
                errorLabel.Text = "KEY JÁ UTILIZADA NESTA SESSÃO"
                activating = false
                return
            end
            points = 50
            category = "MASTER"
        else
            local data = KEY_DATABASE[entered]
            if not data then
                errorLabel.Text = "LICENÇA INVÁLIDA"
                activating = false
                return
            end
            if State.UsedKeys[entered] then
                errorLabel.Text = "KEY JÁ UTILIZADA NESTA SESSÃO"
                activating = false
                return
            end
            points = data.Points
            category = data.Category
            if data.Duration then
                expiration = os.time() + data.Duration
            end
        end

        State.UsedKeys[entered] = true
        State.LicensePoints = points
        State.LicenseType = category
        State.Expiration = expiration
        State.Licensed = true

        Tween(card, 0.18, {BackgroundTransparency = 1})
        task.wait(0.2)
        if frame.Parent then frame:Destroy() end

        CreateMain()
        CreateFloatingButton()

        -- License timer, once per second only.
        task.spawn(function()
            while State.Running and State.Expiration do
                local remaining = State.Expiration - os.time()
                if remaining <= 0 then
                    Notify("LICENÇA EXPIRADA")
                    task.wait(0.25)
                    Shutdown()
                    return
                end

                local h = math.floor(remaining / 3600)
                local m = math.floor((remaining % 3600) / 60)
                local s = remaining % 60

                if State.LicenseLabel and State.LicenseLabel.Parent then
                    State.LicenseLabel.Text = string.format("%02d:%02d:%02d", h, m, s)
                end
                task.wait(1)
            end
        end)
    end

    Connect(activate.Activated, activateLicense)
    Connect(input.FocusLost, function(enterPressed)
        if enterPressed then activateLicense() end
    end)
end

--============================================================
-- 19. START
--============================================================

CreateLicenseScreen()

--============================================================
-- END COSMIC DEMON LOCAL V11
--============================================================
