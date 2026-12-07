--[[
============================================================
              8 BIT X MURDER MYSTERY - COSMIC DEMON V1 BETA PURPLE REBUILD
                    SINGLE LOCALSCRIPT
============================================================
Place: StarterPlayer > StarterPlayerScripts

DESIGNED FOR YOUR OWN ROBLOX EXPERIENCE.

Included:
- Pure black/purple/white compact UI, Serif Bold typography, left sidebar and internal scrolling
- Independent draggable floating 👺 button
- Permanent lightweight star background
- Player ESP: stable 2D box, name, distance, health, role label, configurable purple/lilac/white color
- ESP showcase preview embedded in the Visuals catalog
- Optional through-wall overlay in the whitelisted experience
- Killer Auto Farm: when armed, waits for an equipped Knife, teleports behind a nearby player and calls Tool:Activate; stops when Knife disappears
- Automatic once-per-round chat announcement when both Assassin and Sheriff are detected through replicated Tools
- Optional through-wall ESP for the experience creator/admin
- AUXILIO: click right mouse button once to lock, click again to unlock;
  supports Shift Lock center and keeps a valid target selected
- Event-driven role alert when a replicated Knife/Gun Tool appears in a
  player's Character or Backpack; role clears when the Tool leaves both;
  role cache resets every 142 seconds unless an actual round transition resets it earlier
- Three-second role notification with avatar headshots
- Local speed, fly, adjustable fly speed, event-driven noclip and spawn teleport
- Local test godmode (server may override it)
- Hide other PlayerGui ScreenGuis and supported CoreGui elements
- Local demo keys: 1 / 7 / 30 days / lifetime, with a client-side expiry timer
- 25 extra controls: aim options, local tool activation helper, CoreGui toggles and diagnostics
- Local invisibility effect (only this client sees the transparency change)
- Local BindableEvent module bus for coordinating features inside this LocalScript
- Short animated loading screen before the license card
- OP catalog with GHOST: repeatedly plays animation 80315862997135 while enabled

AUTHORIZATION:
The local interface and local test controls are enabled when
PlaceId OR GameId matches 142823291. No creator-name check is used.
This is a client-side gate, not secure server authentication.
The Roblox server can still reject or correct client-side changes.

LIMITATIONS:
- A LocalScript cannot create or control a Roblox server. The BindableEvent below is a client-only module bus.
- A LocalScript cannot force server-authoritative movement, coins, health, damage immunity,
  tool cooldowns, or collision rules. Server systems may correct client changes.
- Local invisibility changes only this client's view; other players may still see the character.
- INTANGIBILIDADE / NOCLIP disables local character collisions; it is not server-side invulnerability.
- Role scanning checks replicated Tool names/attributes in Character and Backpack.
  It cannot inspect private inventories or server-only role data that the client does not receive.
- Auto Farm uses local character PivotTo and Tool:Activate; server movement/damage validation may reject either action.
- Automatic role chat requires the TextChatService RBXGeneral (or another TextChannel) to be available.
- Local keys are demonstrative, stored only in client memory, and are not secure licenses.
  Their countdown runs locally while this client session is active; leaving resets the local demo state.
- No tracer is implemented.
- GHOST loads animation 80315862997135 with an explicit loading check; missing permission or rig mismatch is reported and the toggle resets cleanly.
============================================================
]]

--============================================================
-- 01. SERVICES
--============================================================

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local StarterGui = game:GetService("StarterGui")
local GuiService = game:GetService("GuiService")
local CollectionService = game:GetService("CollectionService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TextChatService = game:GetService("TextChatService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

--============================================================
-- 02. CONFIGURATION
--============================================================

local CONFIG = {
    Name = "8 BIT X MURDER MYSTERY",
    Version = "V1 BETA - PURPLE ESP / LOCAL INVISIBILITY / ESP PREVIEW",

    -- Accepts the supplied PlaceId or UniverseId.
    AllowedExperienceId = 142823291,

    Width = 525, -- fixed compact layout; no expand/compact toggle
    Height = 355,

    MenuKey = Enum.KeyCode.RightControl,
    StarCount = 30,

    ESPUpdateRate = 1 / 30, -- stable 30 Hz overlay refresh
    ESPMaxDistance = 2500,
    RoleScanRate = 0.20, -- fast fallback scan; inventory events trigger immediate rechecks
    MovementUpdateRate = 1 / 30,

    DefaultSpeed = 24,
    MinSpeed = 16,
    MaxSpeed = 60,

    DefaultFlySpeed = 42,
    MinFlySpeed = 10,
    MaxFlySpeed = 120,

    DefaultFOVCircle = 220,
    AimRadius = 190,
    AimSmoothness = 0.035,
    AimAcquireInterval = 0.12,

    RoleRoundSeconds = 142, -- 2 minutes 22 seconds if no round attributes are published
    RoleAlertSeconds = 3,

    AutoFarmInterval = 0.65,
    AutoFarmMaxDistance = 500,
    AutoFarmBehindOffset = 3.25,
    ToolRepeatInterval = 0.16,
    UtilityRefreshRate = 0.25,

}

--============================================================
-- 02A. EXPERIENCE ID GATE
--============================================================
-- The script initializes only inside the requested experience.
-- Roblox PlaceId identifies a place; GameId identifies its universe.
-- Accepting either makes this work whether 142823291 is either ID.

local ALLOWED_ID = tonumber(CONFIG.AllowedExperienceId)
local CURRENT_PLACE_ID = tonumber(game.PlaceId) or 0
local CURRENT_UNIVERSE_ID = tonumber(game.GameId) or 0

local function IsAllowedExperience()
    return ALLOWED_ID ~= nil
        and (CURRENT_PLACE_ID == ALLOWED_ID
        or CURRENT_UNIVERSE_ID == ALLOWED_ID)
end

local EXPERIENCE_AUTHORIZED = IsAllowedExperience()

if not EXPERIENCE_AUTHORIZED then
    warn(string.format(
        "8 BIT X MURDER MYSTERY V1 BETA: ID não corresponde. Permitido=%s | PlaceId=%s | GameId=%s",
        tostring(ALLOWED_ID),
        tostring(CURRENT_PLACE_ID),
        tostring(CURRENT_UNIVERSE_ID)
    ))
    return
end

local COLORS = {
    Background = Color3.fromRGB(0, 0, 0),
    Panel = Color3.fromRGB(5, 3, 9),
    Panel2 = Color3.fromRGB(15, 8, 25),
    Panel3 = Color3.fromRGB(29, 15, 47),

    Purple = Color3.fromRGB(139, 75, 210),
    Bright = Color3.fromRGB(201, 151, 255),
    DeepPurple = Color3.fromRGB(48, 23, 76),

    White = Color3.fromRGB(255, 252, 255),
    Gray = Color3.fromRGB(169, 145, 193),
    DarkGray = Color3.fromRGB(43, 29, 59),

}

-- ESP color presets are intentionally limited to the requested palette.
local ESP_COLOR_PRESETS = {
    {Name = "ROXO", Color = Color3.fromRGB(190, 120, 255)},
    {Name = "LILÁS", Color = Color3.fromRGB(220, 185, 255)},
    {Name = "BRANCO", Color = Color3.fromRGB(255, 255, 255)},
}

--============================================================
-- 03. AUTHORIZATION BY EXPERIENCE ID ONLY
--============================================================
-- The supplied experience ID is the only local authorization gate.
-- All local test controls are unlocked when PlaceId OR GameId matches.
-- This is a client-side convenience check, not secure access control.

local IS_ADMIN = EXPERIENCE_AUTHORIZED

--============================================================
-- 04. STATE
--============================================================

local State = {
    Running = true,
    Licensed = false,
    LicensePoints = 0,
    LicenseType = "NONE",
    Expiration = nil,
    UsedKeys = {},

    IsAdmin = IS_ADMIN,
    MenuOpen = true,
    WaitingForKey = false,
    WaitingForFlyKey = false,
    MenuKey = CONFIG.MenuKey,
    SelectedTab = "AUXILIO",

    Features = {
        ghost = false,
        aimAssist = false,
        hideUIs = false,
        fovCircle = false,
        crosshair = false,

        espBox = false,
        espName = false,
        espDistance = false,
        espHealth = false,
        espRole = true,
        espThroughWalls = IS_ADMIN,
        espOnlyKiller = false,
        espPreview = true,
        localInvisible = false,
        roleAlert = true,
        autoAnnounceRoles = true,
        autoFarm = false,

        -- Ten local-only utility widgets/options.
        fpsCounter = false,
        pingCounter = false,
        clockWidget = false,
        sessionTimer = false,
        positionHUD = false,
        speedHUD = false,
        healthHUD = false,
        playerCountHUD = false,
        cameraHUD = false,
        lowEffects = false,

        -- 25 additional controls / diagnostics.
        aimThroughWalls = false,
        aimTeamCheck = false,
        aimHeadTarget = true,
        aimPrediction = false,
        noToolCooldown = false,
        hideChatOnly = false,
        hidePlayerListOnly = false,
        hideBackpackOnly = false,
        hideHealthOnly = false,
        hideEmotesOnly = false,
        showCurrentTool = false,
        showTeam = false,
        showJumpPower = false,
        showMoveDirection = false,
        showHumanoidState = false,
        showRigType = false,
        showAccountAge = false,
        showPlaceId = false,
        showGameId = false,
        showTimeOfDay = false,
        showGravity = false,
        showCameraMode = false,
        showCameraZoom = false,
        showToolStatus = false,
        showServerTime = false,

        speed = false,
        fly = false,
        noclip = false,
        godmode = false,
        trail = false,

        roleAlert = true,
        notifications = true,
        transitions = true,
        animatedBorder = true,
    },

    SpeedValue = CONFIG.DefaultSpeed,
    FlySpeed = CONFIG.DefaultFlySpeed,
    FOVCircleSize = CONFIG.DefaultFOVCircle,
    Combo = 0,
    SessionStarted = os.clock(),
    ESPColorIndex = 1,
    ESPColorName = "ROXO",
    ESPColor = Color3.fromRGB(190, 120, 255),
    LocalTransparencyOriginal = {},
    LocalInvisibleConnection = nil,
    ClientModuleBus = nil,
    UtilityHUD = nil,
    UtilityHUDText = nil,

    Character = nil,
    Humanoid = nil,
    Root = nil,
    OriginalWalkSpeed = nil,
    OriginalJumpPower = nil,
    OriginalJumpHeight = nil,
    OriginalMaxHealth = nil,

    PreviousPosition = nil,
    OriginalCameraFOV = nil,

    Connections = {},
    PlayerConnections = {},
    PlayerESP = {},
    RoleCache = {},
    RoleAlertToken = 0,
    RoleAlertData = {},
    RoleAlertSlots = {},

    Stars = {},
    LastESPUpdate = 0,
    LastRoleScan = 0,
    LastMovementUpdate = 0,

    Screen = nil,
    Main = nil,
    Floating = nil,
    MainStroke = nil,
    MainScale = nil,
    LicenseLabel = nil,
    NotificationHolder = nil,
    RoleAlertFrame = nil,
    FOVCircle = nil,
    Crosshair = nil,
    Pages = {},
    TabButtons = {},

    HiddenScreenGuis = {},
    CoreGuiStates = {},
    HideGuiConnection = nil,

    FlyAttachment = nil,
    FlyVelocity = nil,
    FlyOrientation = nil,
    NoclipOriginal = {},
    NoclipConnection = nil,
    IntangibleOriginal = {},
    IntangibleConnection = nil,
    TrailObject = nil,
    TrailAttachments = {},

    AimToggled = false,

    GhostTrack = nil,
    GhostAnimation = nil,
    GhostRequestId = 0,

    FeatureRefresh = {},
    RoleAnnouncementSent = false,
    AutoFarmHadKnife = false,
    AutoFarmMissingKnifeSince = nil,
    AutoFarmTarget = nil,
    AutoFarmLastAction = 0,
    AutoFarmLastNotice = 0,
    CurrentAimTarget = nil,
    LastAimAcquire = 0,
    LastToolRepeat = 0,
    OriginalToolEnabled = {},

    LastRoundId = nil,
    LastRoundActive = nil,
    RoundTrackingAvailable = false,
    FallbackRoundEndsAt = nil,
    FallbackRoundNumber = 0,
    RoleCheckTokens = {},

    Shutdown = nil,
}

--============================================================
-- 05. LOCAL DEMO LICENSES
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
-- 06. UTILITIES
--============================================================

local function Connect(signal, callback)
    local connection = signal:Connect(callback)
    table.insert(State.Connections, connection)
    return connection
end

local function ConnectPlayer(player, signal, callback)
    local connection = signal:Connect(callback)
    State.PlayerConnections[player] = State.PlayerConnections[player] or {}
    table.insert(State.PlayerConnections[player], connection)
    return connection
end

local SERIF_BOLD_FACE
pcall(function()
    -- Bodoni is a classic serif family; use its bold weight.
    SERIF_BOLD_FACE = Font.new(
        "rbxasset://fonts/families/Bodoni.json",
        Enum.FontWeight.Bold,
        Enum.FontStyle.Normal
    )
end)

local function New(className, properties, parent)
    local object = Instance.new(className)
    for property, value in pairs(properties or {}) do
        object[property] = value
    end

    -- Apply a clear, bold serif style to every interface text element.
    -- The floating emoji keeps its native glyph appearance.
    if object:IsA("TextLabel") or object:IsA("TextButton") or object:IsA("TextBox") then
        if object.Name ~= "ArcadeEmoji" and object.Text ~= "👾" then
            pcall(function()
                if SERIF_BOLD_FACE then
                    object.FontFace = SERIF_BOLD_FACE
                else
                    object.Font = Enum.Font.Bodoni
                end
            end)
        end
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

    local ok, animation = pcall(function()
        return TweenService:Create(
            object,
            TweenInfo.new(duration, Enum.EasingStyle.Quart, Enum.EasingDirection.Out),
            properties
        )
    end)

    if ok and animation then
        animation:Play()
        return animation
    end

    return nil
end

local function Label(parent, text, size, position, font, color)
    return New("TextLabel", {
        Size = size,
        Position = position,
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = color or COLORS.White,
        Font = font or Enum.Font.Gotham,
        TextSize = 15,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
        BorderSizePixel = 0,
    }, parent)
end

local function IsUnlocked(level)
    return State.Licensed and State.LicensePoints >= level
end

--============================================================
-- 07. SCREEN GUI AND STARFIELD
--============================================================

for _, oldName in ipairs({
    "EightBitXMurderMysteryV1Beta",
    "CosmicDemonV1Beta_AimToggle",
}) do
    local oldGui = PlayerGui:FindFirstChild(oldName)
    if oldGui then
        oldGui:Destroy()
    end
end

local Screen = New("ScreenGui", {
    Name = "EightBitXMurderMysteryV1Beta",
    ResetOnSpawn = false,
    IgnoreGuiInset = true, -- matches WorldToViewportPoint ESP coordinates
    DisplayOrder = 10000,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, PlayerGui)

State.Screen = Screen

-- Local module bus: coordinates independent features inside this LocalScript.
-- This is NOT a Roblox server and does not grant server authority.
local ClientModuleBus = Instance.new("BindableEvent")
ClientModuleBus.Name = "8BitXClientModuleBus"
ClientModuleBus.Parent = Screen
State.ClientModuleBus = ClientModuleBus

-- Larger, consistent Serif Bold typography. This also catches text objects
-- created later (notifications, ESP labels and dynamic catalog rows).
local function ApplySerifBoldTypography(object)
    if not (object:IsA("TextLabel") or object:IsA("TextButton") or object:IsA("TextBox")) then
        return
    end

    if object.Name == "ArcadeEmoji" or object.Text == "👾" then
        return
    end

    if object:GetAttribute("SerifBoldApplied") then
        return
    end

    object:SetAttribute("SerifBoldApplied", true)

    pcall(function()
        if SERIF_BOLD_FACE then
            object.FontFace = SERIF_BOLD_FACE
        else
            object.Font = Enum.Font.Bodoni
        end

        -- Increase small labels without changing panel geometry.
        object.TextSize = math.clamp(math.floor(object.TextSize * 1.28 + 0.5), 10, 38)
    end)
end

for _, descendant in ipairs(Screen:GetDescendants()) do
    ApplySerifBoldTypography(descendant)
end

Connect(Screen.DescendantAdded, function(object)
    task.defer(ApplySerifBoldTypography, object)
end)

local StarLayer = New("Frame", {
    Name = "PermanentStars",
    Size = UDim2.fromScale(1, 1),
    BackgroundTransparency = 1,
    ClipsDescendants = true,
    ZIndex = 0,
}, Screen)

local rng = Random.new()
for i = 1, CONFIG.StarCount do
    local star = New("TextLabel", {
        Size = UDim2.fromOffset(7, 7),
        Position = UDim2.fromScale(rng:NextNumber(), rng:NextNumber()),
        BackgroundTransparency = 1,
        Text = (i % 4 == 0) and "✦" or "·",
        TextColor3 = (i % 5 == 0) and COLORS.Bright or COLORS.White,
        TextTransparency = rng:NextNumber(0.25, 0.72),
        Font = Enum.Font.GothamBold,
        TextSize = rng:NextInteger(5, 10),
        ZIndex = 0,
    }, StarLayer)

    table.insert(State.Stars, {
        Object = star,
        Offset = rng:NextNumber(0, 10),
    })
end

--============================================================
-- 08. LOCAL OVERLAYS
--============================================================

local FOVCircle = New("Frame", {
    Name = "FOVCircle",
    Size = UDim2.fromOffset(CONFIG.DefaultFOVCircle, CONFIG.DefaultFOVCircle),
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    BackgroundTransparency = 1,
    Visible = false,
    ZIndex = 20,
}, Screen)
Corner(FOVCircle, 100)
Stroke(FOVCircle, COLORS.Bright, 1.5, 0.2)
State.FOVCircle = FOVCircle

local Crosshair = New("Frame", {
    Name = "Crosshair",
    Size = UDim2.fromOffset(24, 24),
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    BackgroundTransparency = 1,
    Visible = false,
    ZIndex = 25,
}, Screen)

New("Frame", {
    Size = UDim2.fromOffset(2, 24),
    Position = UDim2.fromOffset(11, 0),
    BackgroundColor3 = COLORS.Bright,
    BorderSizePixel = 0,
}, Crosshair)
New("Frame", {
    Size = UDim2.fromOffset(24, 2),
    Position = UDim2.fromOffset(0, 11),
    BackgroundColor3 = COLORS.Bright,
    BorderSizePixel = 0,
}, Crosshair)
State.Crosshair = Crosshair

--============================================================
-- 09. PLAYER ESP OVERLAYS
--============================================================

local function CreatePlayerESP(player)
    if player == LocalPlayer or State.PlayerESP[player] then
        return
    end

    local holder = New("Frame", {
        Name = "ESP_" .. player.UserId,
        Size = UDim2.fromOffset(10, 10),
        BackgroundTransparency = 1,
        Visible = false,
        ZIndex = 100,
    }, Screen)

    local edges = {}
    for i = 1, 4 do
        edges[i] = New("Frame", {
            BackgroundColor3 = COLORS.Bright,
            BorderSizePixel = 0,
            ZIndex = 101,
        }, holder)
    end

    local info = New("TextLabel", {
        Size = UDim2.fromOffset(220, 38),
        BackgroundTransparency = 1,
        Text = "",
        TextColor3 = COLORS.White,
        TextStrokeTransparency = 0.2,
        Font = Enum.Font.GothamBold,
        TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Center,
        TextYAlignment = Enum.TextYAlignment.Bottom,
        AnchorPoint = Vector2.new(0, 0),
        Visible = false,
        ZIndex = 102,
    }, Screen)

    State.PlayerESP[player] = {
        Holder = holder,
        Edges = edges,
        Info = info,
        LastBounds = nil,
        LastValidAt = 0,
    }
end

local function RemovePlayerESP(player)
    local data = State.PlayerESP[player]
    if data then
        if data.Holder then data.Holder:Destroy() end
        if data.Info then data.Info:Destroy() end
        State.PlayerESP[player] = nil
    end

    local connections = State.PlayerConnections[player]
    if connections then
        for _, connection in ipairs(connections) do
            if connection.Connected then
                connection:Disconnect()
            end
        end
        State.PlayerConnections[player] = nil
    end

    State.RoleCache[player] = nil
    State.RoleCheckTokens[player] = nil
end

local ESPRaycastParams = RaycastParams.new()
ESPRaycastParams.FilterType = Enum.RaycastFilterType.Exclude
ESPRaycastParams.IgnoreWater = true

local function IsCharacterVisible(camera, character, root)
    -- In the authorized experience, the optional through-wall setting can
    -- display a target through geometry. Otherwise one raycast is sufficient.
    if State.Features.espThroughWalls and State.IsAdmin then
        return true
    end

    if not camera or not character or not root then
        return false
    end

    ESPRaycastParams.FilterDescendantsInstances = { LocalPlayer.Character }
    local origin = camera.CFrame.Position
    local direction = root.Position - origin
    if direction.Magnitude <= 0.01 then
        return true
    end

    local result = workspace:Raycast(origin, direction, ESPRaycastParams)
    return result == nil or result.Instance:IsDescendantOf(character)
end

local function GetCharacterBounds(character, camera, root)
    if not character or not character.Parent or not camera or not root or not root.Parent then
        return nil
    end

    local viewport = camera.ViewportSize
    if viewport.X <= 0 or viewport.Y <= 0 then
        return nil
    end

    local rootPoint = camera:WorldToViewportPoint(root.Position)
    if rootPoint.Z <= 0.1 then
        return nil
    end

    -- A modest off-screen margin prevents boxes from flickering at screen edges.
    if rootPoint.X < -viewport.X * 0.45
        or rootPoint.X > viewport.X * 1.45
        or rootPoint.Y < -viewport.Y * 0.45
        or rootPoint.Y > viewport.Y * 1.45 then
        return nil
    end

    local ok, boxCFrame, boxSize = pcall(function()
        return character:GetBoundingBox()
    end)
    if not ok or not boxCFrame or not boxSize then
        return nil
    end

    if boxSize.X <= 0 or boxSize.Y <= 0 or boxSize.Z <= 0 then
        return nil
    end

    local minX, minY = math.huge, math.huge
    local maxX, maxY = -math.huge, -math.huge
    local frontCount = 0

    for x = -1, 1, 2 do
        for y = -1, 1, 2 do
            for z = -1, 1, 2 do
                local worldPoint = boxCFrame:PointToWorldSpace(Vector3.new(
                    boxSize.X * x / 2,
                    boxSize.Y * y / 2,
                    boxSize.Z * z / 2
                ))

                local screenPoint = camera:WorldToViewportPoint(worldPoint)
                if screenPoint.Z > 0.1 then
                    frontCount += 1
                    minX = math.min(minX, screenPoint.X)
                    minY = math.min(minY, screenPoint.Y)
                    maxX = math.max(maxX, screenPoint.X)
                    maxY = math.max(maxY, screenPoint.Y)
                end
            end
        end
    end

    -- Require enough valid corners to form a stable rectangle.
    if frontCount < 4 then
        return nil
    end

    if maxX < 0 or maxY < 0 or minX > viewport.X or minY > viewport.Y then
        return nil
    end

    minX = math.clamp(minX, 0, viewport.X)
    minY = math.clamp(minY, 0, viewport.Y)
    maxX = math.clamp(maxX, 0, viewport.X)
    maxY = math.clamp(maxY, 0, viewport.Y)

    local width = maxX - minX
    local height = maxY - minY

    if width < 3 or height < 5
        or width > viewport.X * 0.85
        or height > viewport.Y * 0.95 then
        return nil
    end

    return minX, minY, width, height
end

local function HidePlayerESPData(data)
    if not data then
        return
    end
    if data.Holder and data.Holder.Parent then
        data.Holder.Visible = false
    end
    data.LastBounds = nil
    data.LastValidAt = 0
    if data.Info and data.Info.Parent then
        data.Info.Visible = false
        data.Info.Text = ""
        data.Info.BackgroundTransparency = 1
    end
end

-- All ESP elements use the same purple accent; text has no dark backing plate.
local function GetRoleESPColor(_player, _role)
    return State.ESPColor or COLORS.Bright
end

local function UpdatePlayerESP()
    if not State.Running then
        return
    end

    local boxOn = State.Features.espBox
    local textOn = State.Features.espName
        or State.Features.espDistance
        or State.Features.espHealth
        or State.Features.espRole

    if not boxOn and not textOn then
        for _, data in pairs(State.PlayerESP) do
            HidePlayerESPData(data)
        end
        return
    end

    local camera = workspace.CurrentCamera
    if not camera then
        for _, data in pairs(State.PlayerESP) do
            HidePlayerESPData(data)
        end
        return
    end

    for player, data in pairs(State.PlayerESP) do
        local ok = pcall(function()
            if not player or player.Parent ~= Players
                or not data.Holder or not data.Holder.Parent
                or not data.Info or not data.Info.Parent then
                HidePlayerESPData(data)
                return
            end

            local character = player.Character
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            local root = character and character:FindFirstChild("HumanoidRootPart")

            if not character or not character.Parent
                or not humanoid or humanoid.Health <= 0
                or not root or not root:IsA("BasePart") then
                HidePlayerESPData(data)
                return
            end

            local x, y, width, height = GetCharacterBounds(character, camera, root)
            if not x then
                HidePlayerESPData(data)
                return
            end

            if not IsCharacterVisible(camera, character, root) then
                HidePlayerESPData(data)
                return
            end

            local distanceFromCamera = (camera.CFrame.Position - root.Position).Magnitude
            if distanceFromCamera > (CONFIG.ESPMaxDistance or 2500) then
                HidePlayerESPData(data)
                return
            end

            local roleData = State.RoleCache[player]
            local roleName = roleData and roleData.Role or "INOCENTE"

            -- Optional filter: display only players currently identified as Killer.
            if State.Features.espOnlyKiller and roleName ~= "ASSASSINO" then
                HidePlayerESPData(data)
                return
            end

            local edgeColor = GetRoleESPColor(player, roleName)

            -- Smooth small camera/animation jitter while keeping the ESP responsive.
            local now = os.clock()
            if data.LastBounds then
                local smooth = 0.62
                x = data.LastBounds.X + (x - data.LastBounds.X) * smooth
                y = data.LastBounds.Y + (y - data.LastBounds.Y) * smooth
                width = data.LastBounds.W + (width - data.LastBounds.W) * smooth
                height = data.LastBounds.H + (height - data.LastBounds.H) * smooth
            end
            data.LastBounds = {X = x, Y = y, W = width, H = height}
            data.LastValidAt = now

            if boxOn then
                local holder = data.Holder
                holder.Position = UDim2.fromOffset(x, y)
                holder.Size = UDim2.fromOffset(width, height)
                holder.Visible = true

                local top, bottom, left, right = table.unpack(data.Edges)
                for _, edge in ipairs(data.Edges) do
                    edge.BackgroundColor3 = edgeColor
                end

                top.Position = UDim2.fromOffset(0, 0)
                top.Size = UDim2.new(1, 0, 0, 2)
                bottom.Position = UDim2.new(0, 0, 1, -2)
                bottom.Size = UDim2.new(1, 0, 0, 2)
                left.Position = UDim2.fromOffset(0, 0)
                left.Size = UDim2.new(0, 2, 1, 0)
                right.Position = UDim2.new(1, -2, 0, 0)
                right.Size = UDim2.new(0, 2, 1, 0)
            else
                data.Holder.Visible = false
            end

            local lines = {}
            if State.Features.espName then
                table.insert(lines, player.DisplayName)
            end
            if State.Features.espDistance then
                table.insert(lines, string.format("%d studs", math.floor(distanceFromCamera)))
            end
            if State.Features.espHealth then
                table.insert(lines, string.format(
                    "HP %d/%d",
                    math.floor(humanoid.Health),
                    math.floor(humanoid.MaxHealth)
                ))
            end
            if State.Features.espRole then
                table.insert(lines, roleName)
            end

            if textOn and #lines > 0 then
                data.Info.Text = table.concat(lines, "  |  ")
                data.Info.Position = UDim2.fromOffset(
                    x + width / 2 - 110,
                    math.max(0, y - 23)
                )
                data.Info.Visible = true

                data.Info.TextColor3 = State.ESPColor or COLORS.Bright
                data.Info.BackgroundTransparency = 1
            else
                data.Info.Visible = false
                data.Info.Text = ""
                data.Info.BackgroundTransparency = 1
            end
        end)

        if not ok then
            -- One bad character/overlay must not break the entire ESP update.
            HidePlayerESPData(data)
        end
    end
end

--============================================================
-- 10. ROUND / ROLE DETECTION AND THREE-SECOND ALERT
--============================================================

-- Roles are detected from a matching Tool that is currently inside the
-- player's Character or Backpack. A player stops being marked as soon as
-- the matching Tool is removed from both containers.
-- Knife is the English name used by Murder Mystery-style games.

local function NormalizeRole(value)
    if typeof(value) ~= "string" then
        return nil
    end

    local role = string.upper(string.gsub(value, "[%s_%-]", ""))

    if role == "ASSASSINO" or role == "ASSASSIN"
        or role == "MURDERER" or role == "KILLER"
        or role == "MURDER" then
        return "ASSASSINO"
    end

    if role == "SHERIFF" or role == "XERIFE"
        or role == "POLICE" then
        return "SHERIFF"
    end

    return nil
end

local ROLE_ATTRIBUTE_NAMES = {
    "Role", "RoundRole", "PlayerRole", "TeamRole", "MurderRole",
}

local function RoleFromToolName(toolName)
    if typeof(toolName) ~= "string" then
        return nil
    end

    local name = string.lower(toolName)
    local compact = string.gsub(name, "[%s_%-]", "")

    -- Murderer weapon: Knife (including common renamed variants).
    if string.find(compact, "knife", 1, true)
        or compact == "murderer" then
        return "ASSASSINO"
    end

    -- Sheriff weapon: Gun / Revolver / Pistol.
    if compact == "gun" or compact == "defaultgun"
        or string.find(compact, "sheriffgun", 1, true)
        or string.find(compact, "revolver", 1, true)
        or string.find(compact, "pistol", 1, true) then
        return "SHERIFF"
    end

    return nil
end

local function GetToolRole(tool)
    if not tool or not tool:IsA("Tool") then
        return nil
    end

    local role = RoleFromToolName(tool.Name)
    if role then
        return role
    end

    -- If your own game labels the Tool using a replicated Role attribute,
    -- accept that attribute only while the actual Tool still exists.
    for _, attributeName in ipairs(ROLE_ATTRIBUTE_NAMES) do
        role = NormalizeRole(tool:GetAttribute(attributeName))
        if role then
            return role
        end
    end

    return nil
end

local function FindRoleTool(player)
    if not player then
        return nil, nil
    end

    -- Prefer replicated player/character role attributes when the experience exposes them.
    -- This makes the role label work even when the player keeps their tool hidden server-side.
    for _, attributeName in ipairs(ROLE_ATTRIBUTE_NAMES) do
        local role = NormalizeRole(player:GetAttribute(attributeName))
        if not role and player.Character then
            role = NormalizeRole(player.Character:GetAttribute(attributeName))
        end
        if role then
            return role, player
        end
    end

    local character = player.Character
    local backpack = player:FindFirstChildOfClass("Backpack")
        or player:FindFirstChild("Backpack")

    -- Search both containers: equipping/unequipping does not remove the role.
    -- Dropping/destroying the weapon removes it from both and clears the role.
    local containers = { character, backpack }

    for _, container in ipairs(containers) do
        if container then
            for _, child in ipairs(container:GetChildren()) do
                if child:IsA("Tool") then
                    local role = GetToolRole(child)
                    if role then
                        return role, child
                    end
                end
            end
        end
    end

    return nil, nil
end

local function ResetRoleSlot(role, expectedUserId)
    local slot = State.RoleAlertSlots[role]
    if not slot then
        return
    end

    local current = State.RoleAlertData[role]
    if expectedUserId and current and current.UserId ~= expectedUserId then
        return
    end

    State.RoleAlertData[role] = nil
    slot.Name.Text = "AGUARDANDO..."
    slot.Avatar.Image = ""
end

local function HideRoleAlertWhenEmpty()
    if next(State.RoleAlertData) ~= nil then
        return
    end

    State.RoleAlertToken += 1
    local frame = State.RoleAlertFrame

    if frame and frame.Parent then
        frame.Visible = false
        frame.BackgroundTransparency = 0.03
    end
end

local function ClearPlayerRole(player)
    local cached = State.RoleCache[player]
    if not cached then
        return
    end

    State.RoleCache[player] = nil
    ResetRoleSlot(cached.Role, player.UserId)
    HideRoleAlertWhenEmpty()
end

local function ShowRoleAlert(player, role)
    if not State.Features.roleAlert or not State.RoleAlertFrame then
        return
    end

    local slot = State.RoleAlertSlots[role]
    if not slot then
        return
    end

    State.RoleAlertData[role] = {
        UserId = player.UserId,
        Name = player.DisplayName,
    }

    slot.Name.Text = player.DisplayName
    slot.Avatar.Image = string.format(
        "rbxthumb://type=AvatarHeadShot&id=%d&w=150&h=150",
        player.UserId
    )

    State.RoleAlertToken += 1
    local token = State.RoleAlertToken
    local frame = State.RoleAlertFrame

    frame.Visible = true
    frame.BackgroundTransparency = 1

    if State.RoleAlertStroke then
        if role == "SHERIFF" then
            State.RoleAlertStroke.Color = COLORS.Bright
        elseif role == "ASSASSINO" then
            State.RoleAlertStroke.Color = GetRoleESPColor(player, role)
        else
            State.RoleAlertStroke.Color = COLORS.Bright
        end
    end

    Tween(frame, 0.16, { BackgroundTransparency = 0.03 })

    task.delay(CONFIG.RoleAlertSeconds, function()
        if State.RoleAlertToken ~= token then
            return
        end

        if frame.Parent and next(State.RoleAlertData) ~= nil then
            Tween(frame, 0.16, { BackgroundTransparency = 1 })
            task.wait(0.18)

            if State.RoleAlertToken == token and frame.Parent then
                frame.Visible = false
                frame.BackgroundTransparency = 0.03
            end
        end
    end)
end

local function ClearRoleCache()
    table.clear(State.RoleCache)
    table.clear(State.RoleAlertData)
    State.RoleAnnouncementSent = false

    State.RoleAlertToken += 1

    if State.RoleAlertFrame and State.RoleAlertFrame.Parent then
        State.RoleAlertFrame.Visible = false
        State.RoleAlertFrame.BackgroundTransparency = 0.03
    end

    for _, slot in pairs(State.RoleAlertSlots) do
        if slot.Name then
            slot.Name.Text = "AGUARDANDO..."
        end
        if slot.Avatar then
            slot.Avatar.Image = ""
        end
    end
end

local function ReadRoundAttribute(attributeName)
    local value = ReplicatedStorage:GetAttribute(attributeName)
    if value == nil then
        value = workspace:GetAttribute(attributeName)
    end
    return value
end

local function InterpretRoundActive()
    local boolNames = {
        "RoundActive", "InRound", "MatchActive", "IsRoundActive",
    }

    for _, name in ipairs(boolNames) do
        local value = ReadRoundAttribute(name)
        if typeof(value) == "boolean" then
            return value, true
        end
    end

    local stateNames = { "RoundState", "MatchState", "GameState" }

    for _, name in ipairs(stateNames) do
        local value = ReadRoundAttribute(name)

        if typeof(value) == "string" then
            local normalized = string.lower(value)

            if normalized == "active" or normalized == "playing"
                or normalized == "started" or normalized == "inround"
                or normalized == "in round" or normalized == "live"
                or normalized == "round" then
                return true, true
            end

            if normalized == "lobby" or normalized == "intermission"
                or normalized == "waiting" or normalized == "ended"
                or normalized == "end" or normalized == "betweenrounds" then
                return false, true
            end
        end
    end

    return nil, false
end

local function CheckRoundState()
    local now = os.clock()

    local roundId = ReadRoundAttribute("RoundId")
        or ReadRoundAttribute("RoundID")
        or ReadRoundAttribute("MatchId")

    local roundActive, trackingAvailable = InterpretRoundActive()
    State.RoundTrackingAvailable = trackingAvailable or roundId ~= nil

    local realRoundChanged = false

    -- Prefer real round signals when the experience publishes them.
    if State.RoundTrackingAvailable then
        if State.LastRoundId ~= nil and roundId ~= nil
            and roundId ~= State.LastRoundId then
            realRoundChanged = true
        end

        if State.LastRoundActive ~= nil and roundActive ~= nil
            and State.LastRoundActive ~= roundActive then
            realRoundChanged = true
        end

        if roundId ~= nil then
            State.LastRoundId = roundId
        end

        if roundActive ~= nil then
            State.LastRoundActive = roundActive
        end
    end

    -- Also enforce a 142-second local round window. This guarantees the
    -- requested reset even if the game exposes a RoundId but forgets to
    -- update it. A real round transition restarts the 142-second window.
    if realRoundChanged then
        ClearRoleCache()
        State.FallbackRoundEndsAt = now + CONFIG.RoleRoundSeconds
    elseif not State.FallbackRoundEndsAt then
        State.FallbackRoundEndsAt = now + CONFIG.RoleRoundSeconds
    elseif now >= State.FallbackRoundEndsAt then
        ClearRoleCache()
        State.FallbackRoundNumber += 1
        State.FallbackRoundEndsAt = now + CONFIG.RoleRoundSeconds
    end

    if State.RoundTrackingAvailable then
        return roundActive
    end

    return true
end

local TryAnnounceRolesInChat

local function CheckPlayerRole(player)
    if not State.IsAdmin or not player then
        return
    end

    local roundActive = CheckRoundState()
    if roundActive == false then
        ClearPlayerRole(player)
        return
    end

    local role, tool = FindRoleTool(player)
    local cached = State.RoleCache[player]

    -- No Knife/Gun in Character OR Backpack means the player no longer
    -- holds that role. This also clears the ESP role label and alert card.
    if not role or not tool then
        if cached then
            ClearPlayerRole(player)
        end
        return
    end

    -- Same role and same Tool instance: do not repeat the notification.
    if cached and cached.Role == role and cached.Tool == tool then
        return
    end

    State.RoleCache[player] = {
        Role = role,
        Tool = tool,
        RoundId = State.LastRoundId,
        DetectedAt = os.clock(),
    }

    ShowRoleAlert(player, role)
    if TryAnnounceRolesInChat then
        TryAnnounceRolesInChat()
    end
end

local function ScheduleRoleCheck(player)
    if not player then
        return
    end

    local token = (State.RoleCheckTokens[player] or 0) + 1
    State.RoleCheckTokens[player] = token

    -- Small debounce lets a Tool move from Character to Backpack before
    -- checking whether it was truly dropped/removed from the inventory.
    task.delay(0.10, function()
        if not State.Running or player.Parent ~= Players then
            return
        end

        if State.RoleCheckTokens[player] ~= token then
            return
        end

        CheckPlayerRole(player)
    end)
end

local function ScanRoles()
    if not State.IsAdmin then
        return
    end

    local roundActive = CheckRoundState()
    if roundActive == false then
        return
    end

    for _, player in ipairs(Players:GetPlayers()) do
        CheckPlayerRole(player)
    end
end

--============================================================
-- 11. UI HIDING / RESTORATION
--============================================================

local CORE_GUI_TYPES = {
    Enum.CoreGuiType.Backpack,
    Enum.CoreGuiType.Chat,
    Enum.CoreGuiType.Health,
    Enum.CoreGuiType.PlayerList,
    Enum.CoreGuiType.EmotesMenu,
}

local function HideGameUIs(enabled)
    if enabled then
        for _, coreType in ipairs(CORE_GUI_TYPES) do
            local ok, current = pcall(function()
                return StarterGui:GetCoreGuiEnabled(coreType)
            end)
            if ok then
                State.CoreGuiStates[coreType] = current
                pcall(function()
                    StarterGui:SetCoreGuiEnabled(coreType, false)
                end)
            end
        end

        for _, gui in ipairs(PlayerGui:GetChildren()) do
            if gui:IsA("ScreenGui") and gui ~= Screen then
                if State.HiddenScreenGuis[gui] == nil then
                    State.HiddenScreenGuis[gui] = gui.Enabled
                end
                gui.Enabled = false
            end
        end

        if not State.HideGuiConnection then
            State.HideGuiConnection = PlayerGui.ChildAdded:Connect(function(child)
                if State.Features.hideUIs and child:IsA("ScreenGui") and child ~= Screen then
                    State.HiddenScreenGuis[child] = child.Enabled
                    child.Enabled = false
                end
            end)
        end
    else
        for coreType, wasEnabled in pairs(State.CoreGuiStates) do
            pcall(function()
                StarterGui:SetCoreGuiEnabled(coreType, wasEnabled)
            end)
        end
        table.clear(State.CoreGuiStates)

        for gui, wasEnabled in pairs(State.HiddenScreenGuis) do
            if gui and gui.Parent then
                gui.Enabled = wasEnabled
            end
        end
        table.clear(State.HiddenScreenGuis)

        if State.HideGuiConnection then
            State.HideGuiConnection:Disconnect()
            State.HideGuiConnection = nil
        end
    end
end

--============================================================
-- 12. MOVEMENT: SPEED / FLY / NOCLIP / GODMODE / SPAWN
--============================================================

local function RestoreSpeed()
    if State.Humanoid and State.Humanoid.Parent and State.OriginalWalkSpeed then
        State.Humanoid.WalkSpeed = State.OriginalWalkSpeed
    end
end

local function SetSpeed(enabled)
    if not State.IsAdmin then return false end
    if not State.Humanoid then return false end

    if enabled then
        State.Humanoid.WalkSpeed = State.SpeedValue
    else
        RestoreSpeed()
    end
    return true
end

local function StopFly()
    if State.FlyVelocity then
        State.FlyVelocity:Destroy()
        State.FlyVelocity = nil
    end
    if State.FlyOrientation then
        State.FlyOrientation:Destroy()
        State.FlyOrientation = nil
    end
    if State.FlyAttachment then
        State.FlyAttachment:Destroy()
        State.FlyAttachment = nil
    end
end

local function StartFly()
    if not State.IsAdmin or not State.Root or not State.Root.Parent then
        return false
    end

    StopFly()

    local attachment = New("Attachment", {
        Name = "CosmicFlyAttachment",
    }, State.Root)

    local velocity = New("LinearVelocity", {
        Name = "CosmicFlyVelocity",
        Attachment0 = attachment,
        RelativeTo = Enum.ActuatorRelativeTo.World,
        MaxForce = 1000000,
        VectorVelocity = Vector3.zero,
    }, State.Root)

    local orientation = New("AlignOrientation", {
        Name = "CosmicFlyOrientation",
        Attachment0 = attachment,
        Mode = Enum.OrientationAlignmentMode.OneAttachment,
        MaxTorque = 1000000,
        Responsiveness = 12,
    }, State.Root)

    State.FlyAttachment = attachment
    State.FlyVelocity = velocity
    State.FlyOrientation = orientation

    return true
end

local function RestoreNoclip()
    for part, oldValue in pairs(State.NoclipOriginal) do
        if part and part.Parent then
            part.CanCollide = oldValue
        end
    end
    table.clear(State.NoclipOriginal)
end

local function SetNoclip(enabled)
    if not State.IsAdmin then return false end
    local character = State.Character
    if not character or not character.Parent then return false end

    if not enabled then
        if State.NoclipConnection then
            State.NoclipConnection:Disconnect()
            State.NoclipConnection = nil
        end
        RestoreNoclip()
        return true
    end

    -- Cache original collision state once; do not rescan the character every frame.
    for _, part in ipairs(character:GetDescendants()) do
        if part:IsA("BasePart") then
            if State.NoclipOriginal[part] == nil then
                State.NoclipOriginal[part] = part.CanCollide
            end
            part.CanCollide = false
        end
    end

    if State.NoclipConnection then
        State.NoclipConnection:Disconnect()
        State.NoclipConnection = nil
    end

    State.NoclipConnection = character.DescendantAdded:Connect(function(part)
        if State.Running and State.Features.noclip and part:IsA("BasePart") then
            if State.NoclipOriginal[part] == nil then
                State.NoclipOriginal[part] = part.CanCollide
            end
            part.CanCollide = false
        end
    end)

    return true
end

local function ApplyGodmode(enabled)
    if not State.IsAdmin or not State.Humanoid then return false end

    local humanoid = State.Humanoid
    if enabled then
        if State.OriginalMaxHealth == nil then
            State.OriginalMaxHealth = humanoid.MaxHealth
        end
        humanoid.MaxHealth = 1000000
        humanoid.Health = humanoid.MaxHealth
    else
        if State.OriginalMaxHealth then
            humanoid.MaxHealth = State.OriginalMaxHealth
            humanoid.Health = math.min(humanoid.Health, humanoid.MaxHealth)
        end
        State.OriginalMaxHealth = nil
    end

    return true
end

local function ApplyTrail(enabled)
    if State.TrailObject then
        State.TrailObject:Destroy()
        State.TrailObject = nil
    end

    for _, attachment in ipairs(State.TrailAttachments) do
        if attachment and attachment.Parent then attachment:Destroy() end
    end
    table.clear(State.TrailAttachments)

    if not enabled then return true end
    if not State.Root or not State.Root.Parent then return false end

    local a0 = New("Attachment", {Position = Vector3.new(0, 1, 0)}, State.Root)
    local a1 = New("Attachment", {Position = Vector3.new(0, -1, 0)}, State.Root)
    table.insert(State.TrailAttachments, a0)
    table.insert(State.TrailAttachments, a1)

    State.TrailObject = New("Trail", {
        Attachment0 = a0,
        Attachment1 = a1,
        Lifetime = 0.35,
        Color = ColorSequence.new(COLORS.Bright, COLORS.DeepPurple),
        LightEmission = 0.55,
        FaceCamera = true,
    }, State.Root)

    return true
end

local function RestoreLocalTransparency()
    if State.LocalInvisibleConnection then
        State.LocalInvisibleConnection:Disconnect()
        State.LocalInvisibleConnection = nil
    end

    for object, original in pairs(State.LocalTransparencyOriginal) do
        if object and object.Parent then
            pcall(function()
                if object:IsA("BasePart") then
                    object.LocalTransparencyModifier = original
                elseif object:IsA("Decal") or object:IsA("Texture") then
                    object.Transparency = original
                end
            end)
        end
    end
    table.clear(State.LocalTransparencyOriginal)
end

local SetLocalInvisibility

SetLocalInvisibility = function(enabled)
    local character = LocalPlayer.Character
    if not character or not character.Parent then
        return false
    end

    RestoreLocalTransparency()

    if not enabled then
        return true
    end

    local function ApplyToObject(object)
        if object:IsA("BasePart") then
            if State.LocalTransparencyOriginal[object] == nil then
                State.LocalTransparencyOriginal[object] = object.LocalTransparencyModifier
            end
            object.LocalTransparencyModifier = 1
        elseif object:IsA("Decal") or object:IsA("Texture") then
            if State.LocalTransparencyOriginal[object] == nil then
                State.LocalTransparencyOriginal[object] = object.Transparency
            end
            object.Transparency = 1
        end
    end

    for _, object in ipairs(character:GetDescendants()) do
        ApplyToObject(object)
    end

    State.LocalInvisibleConnection = character.DescendantAdded:Connect(function(object)
        if State.Running and State.Features.localInvisible then
            ApplyToObject(object)
        end
    end)

    return true
end

local function TeleportToSpawn()
    if not State.IsAdmin then
        return false
    end

    local character = LocalPlayer.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    if not root then return false end

    local nearestSpawn = nil
    local nearestDistance = math.huge

    for _, object in ipairs(workspace:GetDescendants()) do
        if object:IsA("SpawnLocation") then
            local distance = (root.Position - object.Position).Magnitude
            if distance < nearestDistance then
                nearestDistance = distance
                nearestSpawn = object
            end
        end
    end

    if not nearestSpawn then
        return false
    end

    State.PreviousPosition = root.CFrame
    character:PivotTo(nearestSpawn.CFrame + Vector3.new(0, 4, 0))
    return true
end

local function ReturnToPreviousPosition()
    if not State.IsAdmin or not State.PreviousPosition then
        return false
    end

    local character = LocalPlayer.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    if not root then return false end

    character:PivotTo(State.PreviousPosition)
    State.PreviousPosition = nil
    return true
end

--============================================================
-- 13. AIM ASSIST: TOGGLE WITH RIGHT MOUSE BUTTON
--============================================================

local AimRaycastParams = RaycastParams.new()
AimRaycastParams.FilterType = Enum.RaycastFilterType.Exclude
AimRaycastParams.IgnoreWater = true

local function IsTargetVisible(camera, character, root)
    -- In the supplied authorized experience, this toggle allows the local
    -- camera aid to retain a target even when world geometry blocks the ray.
    if State.IsAdmin and State.Features.aimThroughWalls then
        return true
    end
    AimRaycastParams.FilterDescendantsInstances = {LocalPlayer.Character}
    local direction = root.Position - camera.CFrame.Position
    local result = workspace:Raycast(camera.CFrame.Position, direction, AimRaycastParams)
    return result == nil or result.Instance:IsDescendantOf(character)
end

local function GetAimPart(character)
    if not character then return nil end
    if State.Features.aimHeadTarget then
        return character:FindFirstChild("Head")
            or character:FindFirstChild("HumanoidRootPart")
    end
    return character:FindFirstChild("HumanoidRootPart")
        or character:FindFirstChild("Head")
end

local function FindAimTarget()
    local camera = workspace.CurrentCamera
    if not camera then return nil end

    local mousePosition
    if UserInputService.MouseBehavior == Enum.MouseBehavior.LockCenter then
        mousePosition = camera.ViewportSize / 2
    else
        local inset = GuiService:GetGuiInset()
        local rawMouse = UserInputService:GetMouseLocation()
        mousePosition = Vector2.new(rawMouse.X - inset.X, rawMouse.Y - inset.Y)
    end
    local bestPlayer = nil
    local bestDistance = CONFIG.AimRadius

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local character = player.Character
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            local root = GetAimPart(character)
            local sameTeam = State.Features.aimTeamCheck
                and LocalPlayer.Team ~= nil and player.Team == LocalPlayer.Team

            if humanoid and humanoid.Health > 0 and root and not sameTeam then
                local screenPoint, onScreen = camera:WorldToViewportPoint(root.Position)
                if onScreen and screenPoint.Z > 0 and IsTargetVisible(camera, character, root) then
                    local distance = (Vector2.new(screenPoint.X, screenPoint.Y) - mousePosition).Magnitude
                    if distance < bestDistance then
                        bestDistance = distance
                        bestPlayer = player
                    end
                end
            end
        end
    end

    return bestPlayer
end

local function UpdateAimAssist(deltaTime)
    if not State.Features.aimAssist or not State.AimToggled or not State.IsAdmin then
        State.CurrentAimTarget = nil
        return
    end

    local camera = workspace.CurrentCamera
    if not camera then
        return
    end

    local target = State.CurrentAimTarget
    local targetCharacter = target and target.Character
    local targetHumanoid = targetCharacter and targetCharacter:FindFirstChildOfClass("Humanoid")
    local targetRoot = GetAimPart(targetCharacter)

    -- Keep the lock active until the user clicks M2 again. If the current
    -- player leaves, dies, or respawns without a valid root, acquire another.
    if not target or target.Parent ~= Players
        or not targetHumanoid or targetHumanoid.Health <= 0
        or not targetRoot then
        local now = os.clock()
        if now - State.LastAimAcquire >= CONFIG.AimAcquireInterval then
            State.LastAimAcquire = now
            target = FindAimTarget()
            State.CurrentAimTarget = target
        else
            target = State.CurrentAimTarget
        end
    end

    if not target then
        return
    end

    local character = target.Character
    local head = GetAimPart(character)

    if not head then
        State.CurrentAimTarget = nil
        return
    end

    -- Keep the selected player locked while temporarily occluded; do not
    -- clear the lock and jump to another player merely because a wall passes
    -- between the camera and the selected character.
    if not IsTargetVisible(camera, character, head) then
        return
    end

    local origin = camera.CFrame.Position
    local aimPosition = head.Position
    if State.Features.aimPrediction and head:IsA("BasePart") then
        aimPosition += head.AssemblyLinearVelocity * 0.10
    end
    local desired = CFrame.lookAt(origin, aimPosition)
    local alpha = math.clamp(
        deltaTime / math.max(CONFIG.AimSmoothness, 0.01),
        0,
        1
    )

    camera.CFrame = camera.CFrame:Lerp(desired, alpha)
end

local Notify -- forward declaration: Ghost helpers are defined before the notification UI

--============================================================
-- 14. GHOST ABILITY - REPEATING CHARACTER ANIMATION
--============================================================

local GHOST_ANIMATION_ID = "rbxassetid://80315862997135"

local function StopGhostAnimation(fadeTime)
    -- Invalidate any pending asynchronous load before stopping the current track.
    State.GhostRequestId = (State.GhostRequestId or 0) + 1

    local track = State.GhostTrack
    State.GhostTrack = nil

    if track then
        pcall(function()
            track:Stop(fadeTime or 0.12)
        end)
        pcall(function()
            track:Destroy()
        end)
    end

    local animation = State.GhostAnimation
    State.GhostAnimation = nil

    if animation then
        pcall(function()
            animation:Destroy()
        end)
    end
end

local function PlayGhostAnimation()
    StopGhostAnimation(0)
    local requestId = State.GhostRequestId

    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")

    if not character or not humanoid or humanoid.Health <= 0 then
        Notify("GHOST: PERSONAGEM NÃO ESTÁ PRONTO")
        return false
    end

    -- Use the Animator created by Roblox/server. A client-created Animator
    -- is not a reliable substitute for a character Animator in live games.
    local animator = humanoid:FindFirstChildOfClass("Animator")
    if not animator then
        animator = humanoid:WaitForChild("Animator", 5)
    end

    if not animator or not animator:IsA("Animator") then
        Notify("GHOST: ANIMATOR NÃO ENCONTRADO NO PERSONAGEM")
        warn("COSMIC DEMON GHOST: Humanoid sem Animator replicado.")
        return false
    end

    if not State.Running or not State.Features.ghost
        or State.GhostRequestId ~= requestId
        or LocalPlayer.Character ~= character then
        return false
    end

    local animation = Instance.new("Animation")
    animation.Name = "CosmicGhostAnimation"
    animation.AnimationId = GHOST_ANIMATION_ID
    State.GhostAnimation = animation

    local loaded, trackOrError = pcall(function()
        return animator:LoadAnimation(animation)
    end)

    if not loaded or not trackOrError then
        StopGhostAnimation(0)
        warn("COSMIC DEMON GHOST: LoadAnimation falhou:", trackOrError)
        Notify("GHOST: NÃO FOI POSSÍVEL CARREGAR A ANIMAÇÃO")
        return false
    end

    local track = trackOrError
    State.GhostTrack = track

    local played, playError = pcall(function()
        track.Looped = true
        track.Priority = Enum.AnimationPriority.Action
        track:Play(0.12, 1, 1)
    end)

    if not played then
        StopGhostAnimation(0)
        warn("COSMIC DEMON GHOST: Play falhou:", playError)
        Notify("GHOST: NÃO FOI POSSÍVEL INICIAR")
        return false
    end

    -- Keep the toggle ON while Roblox fetches the animation. If the asset
    -- never loads (private/deleted/wrong rig), turn the toggle back OFF and
    -- tell the user the actual likely cause instead of silently failing.
    Notify("GHOST: CARREGANDO ANIMAÇÃO...")

    task.spawn(function()
        local deadline = os.clock() + 8

        while State.Running
            and State.Features.ghost
            and State.GhostRequestId == requestId
            and State.GhostTrack == track
            and os.clock() < deadline do

            local length = 0
            local ok = pcall(function()
                length = track.Length
            end)

            if ok and length > 0 then
                Notify("GHOST ATIVADO — ANIMAÇÃO EM LOOP")
                return
            end

            task.wait(0.15)
        end

        if State.Running
            and State.Features.ghost
            and State.GhostRequestId == requestId
            and State.GhostTrack == track then

            local length = 0
            pcall(function()
                length = track.Length
            end)

            if length <= 0 then
                State.Features.ghost = false
                StopGhostAnimation(0)

                local refresh = State.FeatureRefresh
                    and State.FeatureRefresh.ghost

                if refresh then
                    pcall(refresh)
                end

                warn(
                    "COSMIC DEMON GHOST: a animação não carregou. " ..
                    "Verifique se o ID 80315862997135 existe, é uma animação, " ..
                    "é compatível com o rig (R6/R15) e está autorizada para esta experiência."
                )

                Notify("GHOST: ANIMAÇÃO BLOQUEADA OU INCOMPATÍVEL — VERIFIQUE O ASSET ID")
            end
        end
    end)

    return true
end

--============================================================
-- 15. CHARACTER / PLAYER EVENTS
--============================================================

local function RefreshCharacter(character)
    StopGhostAnimation(0)
    if SetLocalInvisibility then
        pcall(function() SetLocalInvisibility(false) end)
    end
    State.Character = character
    State.Humanoid = nil
    State.Root = nil

    StopFly()
    for tool, wasEnabled in pairs(State.OriginalToolEnabled) do
        if tool and tool.Parent then
            pcall(function() tool.Enabled = wasEnabled end)
        end
    end
    table.clear(State.OriginalToolEnabled)
    if State.NoclipConnection then
        State.NoclipConnection:Disconnect()
        State.NoclipConnection = nil
    end
    RestoreNoclip()

    local humanoid = character:WaitForChild("Humanoid", 10)
    local root = character:WaitForChild("HumanoidRootPart", 10)
    if not State.Running or not humanoid or not root then return end

    State.Humanoid = humanoid
    State.Root = root
    State.OriginalWalkSpeed = humanoid.WalkSpeed
    State.OriginalJumpPower = humanoid.JumpPower
    State.OriginalJumpHeight = humanoid.JumpHeight
    State.OriginalMaxHealth = humanoid.MaxHealth

    if State.Features.speed then
        SetSpeed(true)
    end
    if State.Features.fly then
        StartFly()
    end
    if State.Features.noclip then
        SetNoclip(true)
    end
    if State.Features.trail then
        ApplyTrail(true)
    end
    if State.Features.godmode then
        ApplyGodmode(true)
    end
    if State.Features.localInvisible and SetLocalInvisibility then
        SetLocalInvisibility(true)
    end
    if State.Features.ghost then
        task.defer(function()
            if State.Running and State.Features.ghost and LocalPlayer.Character == character then
                PlayGhostAnimation()
            end
        end)
    end
end

Connect(LocalPlayer.CharacterAdded, RefreshCharacter)
if LocalPlayer.Character then
    task.spawn(RefreshCharacter, LocalPlayer.Character)
end

local function RegisterPlayer(player)
    if player ~= LocalPlayer then
        CreatePlayerESP(player)
    end

    local watchedContainers = {}

    local function WatchRoleContainer(container)
        if not container or watchedContainers[container] then
            return
        end

        watchedContainers[container] = true

        ConnectPlayer(player, container.ChildAdded, function(child)
            if child:IsA("Tool") then
                ScheduleRoleCheck(player)
            end
        end)

        ConnectPlayer(player, container.ChildRemoved, function(child)
            if child:IsA("Tool") then
                ScheduleRoleCheck(player)
            end
        end)

        -- Initial scan of tools already present in this container.
        for _, child in ipairs(container:GetChildren()) do
            if child:IsA("Tool") then
                ScheduleRoleCheck(player)
                break
            end
        end
    end

    local function WatchCharacter(character)
        local data = State.PlayerESP[player]
        if data then
            data.Holder.Visible = false
            data.Info.Visible = false
        end

        WatchRoleContainer(character)
        ScheduleRoleCheck(player)
    end

    local function WatchBackpack(backpack)
        WatchRoleContainer(backpack)
        ScheduleRoleCheck(player)
    end

    ConnectPlayer(player, player.CharacterAdded, WatchCharacter)

    ConnectPlayer(player, player.ChildAdded, function(child)
        if child:IsA("Backpack") or child.Name == "Backpack" then
            WatchBackpack(child)
        end
    end)

    ConnectPlayer(player, player.ChildRemoved, function(child)
        if child:IsA("Backpack") or child.Name == "Backpack" then
            ScheduleRoleCheck(player)
        end
    end)

    local backpack = player:FindFirstChildOfClass("Backpack")
        or player:FindFirstChild("Backpack")

    if backpack then
        WatchBackpack(backpack)
    end

    if player.Character then
        WatchCharacter(player.Character)
    end

    for _, attributeName in ipairs(ROLE_ATTRIBUTE_NAMES) do
        ConnectPlayer(
            player,
            player:GetAttributeChangedSignal(attributeName),
            function()
                ScheduleRoleCheck(player)
            end
        )
        if player.Character then
            ConnectPlayer(
                player,
                player.Character:GetAttributeChangedSignal(attributeName),
                function()
                    ScheduleRoleCheck(player)
                end
            )
        end
    end

    ConnectPlayer(
        player,
        player:GetPropertyChangedSignal("Team"),
        function()
            ScheduleRoleCheck(player)
        end
    )
end

for _, player in ipairs(Players:GetPlayers()) do
    RegisterPlayer(player)
end

Connect(Players.PlayerAdded, RegisterPlayer)
Connect(Players.PlayerRemoving, function(player)
    -- Remove the role card immediately when its owner leaves.
    ClearPlayerRole(player)
    RemovePlayerESP(player)
end)

--============================================================
-- 15. NOTIFICATIONS
--============================================================

local NotificationHolder = New("Frame", {
    Size = UDim2.fromOffset(250, 200),
    Position = UDim2.new(1, -260, 0, 70),
    BackgroundTransparency = 1,
    ZIndex = 500,
}, Screen)

State.NotificationHolder = NotificationHolder

New("UIListLayout", {
    Padding = UDim.new(0, 6),
    HorizontalAlignment = Enum.HorizontalAlignment.Right,
    SortOrder = Enum.SortOrder.LayoutOrder,
}, NotificationHolder)

Notify = function(message)
    if not State.Running or not State.Features.notifications then return end

    local item = New("Frame", {
        Size = UDim2.fromOffset(238, 40),
        BackgroundColor3 = COLORS.Panel2,
        BackgroundTransparency = 0.04,
        BorderSizePixel = 0,
        ZIndex = 501,
    }, NotificationHolder)
    Corner(item, 6)
    Stroke(item, COLORS.Purple, 1)

    New("Frame", {
        Size = UDim2.new(0, 3, 1, -8),
        Position = UDim2.fromOffset(5, 4),
        BackgroundColor3 = COLORS.Bright,
        BorderSizePixel = 0,
        ZIndex = 502,
    }, item)

    local text = Label(item, message, UDim2.new(1, -22, 1, 0), UDim2.fromOffset(15, 0), Enum.Font.GothamBold, COLORS.White)
    text.TextSize = 9
    text.ZIndex = 503

    item.BackgroundTransparency = 1
    text.TextTransparency = 1
    Tween(item, 0.14, {BackgroundTransparency = 0.04})
    Tween(text, 0.14, {TextTransparency = 0})

    task.delay(2.5, function()
        if item.Parent then
            Tween(item, 0.16, {BackgroundTransparency = 1})
            Tween(text, 0.16, {TextTransparency = 1})
            task.wait(0.18)
            if item.Parent then item:Destroy() end
        end
    end)
end

--============================================================
-- 15A. AUTOMATIC ROLE ANNOUNCEMENT (ONCE PER ROUND)
--============================================================

TryAnnounceRolesInChat = function()
    if not State.Features.autoAnnounceRoles or State.RoleAnnouncementSent then
        return
    end

    local killerName, sheriffName

    for player, roleData in pairs(State.RoleCache) do
        if player and player.Parent == Players and roleData then
            if roleData.Role == "ASSASSINO" and not killerName then
                killerName = player.DisplayName
            elseif roleData.Role == "SHERIFF" and not sheriffName then
                sheriffName = player.DisplayName
            end
        end
    end

    if not killerName or not sheriffName then
        return
    end

    local channels = TextChatService:FindFirstChild("TextChannels")
    local channel = channels and channels:FindFirstChild("RBXGeneral")

    if not channel and channels then
        for _, candidate in ipairs(channels:GetChildren()) do
            if candidate:IsA("TextChannel") then
                channel = candidate
                break
            end
        end
    end

    if not channel or not channel:IsA("TextChannel") then
        return
    end

    local message = string.format(
        "ROUND ROLES | ASSASSINO: %s | SHERIFF: %s",
        killerName,
        sheriffName
    )

    -- Mark before sending so role scans cannot post duplicate messages.
    State.RoleAnnouncementSent = true

    task.spawn(function()
        local ok = pcall(function()
            channel:SendAsync(message)
        end)

        if not ok and State.Running then
            State.RoleAnnouncementSent = false
            Notify("NÃO FOI POSSÍVEL ENVIAR OS PAPÉIS NO CHAT")
        end
    end)
end

--============================================================
-- 15B. KILLER AUTO-FARM (LOCAL CHARACTER + EQUIPPED TOOL)
--============================================================

local function FindLocalKnife()
    local character = LocalPlayer.Character
    if not character then
        return nil, false, false
    end

    -- An equipped Knife is required to activate the Tool.
    for _, child in ipairs(character:GetChildren()) do
        if child:IsA("Tool") and GetToolRole(child) == "ASSASSINO" then
            return child, true, true
        end
    end

    -- Check Backpack so Auto Farm can remain armed during a short equip swap.
    local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
        or LocalPlayer:FindFirstChild("Backpack")

    if backpack then
        for _, child in ipairs(backpack:GetChildren()) do
            if child:IsA("Tool") and GetToolRole(child) == "ASSASSINO" then
                return child, false, true
            end
        end
    end

    return nil, false, false
end

local function FindNearestFarmTarget()
    local root = State.Root
    if not root or not root.Parent then
        return nil
    end

    local nearestPlayer = nil
    local nearestDistance = CONFIG.AutoFarmMaxDistance

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local character = player.Character
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            local targetRoot = character and character:FindFirstChild("HumanoidRootPart")

            local knownRole = State.RoleCache[player]
            local isOtherKiller = knownRole and knownRole.Role == "ASSASSINO"

            if character and humanoid and humanoid.Health > 0
                and targetRoot and targetRoot:IsA("BasePart")
                and not isOtherKiller then

                local distance = (root.Position - targetRoot.Position).Magnitude
                if distance < nearestDistance then
                    nearestDistance = distance
                    nearestPlayer = player
                end
            end
        end
    end

    return nearestPlayer
end

local function StopAutoFarm(reason)
    if not State.Features.autoFarm then
        return
    end

    State.Features.autoFarm = false
    State.AutoFarmHadKnife = false
    State.AutoFarmMissingKnifeSince = nil
    State.AutoFarmTarget = nil
    State.AutoFarmLastAction = 0

    local refresh = State.FeatureRefresh and State.FeatureRefresh.autoFarm
    if refresh then
        pcall(refresh)
    end

    if reason then
        Notify(reason)
    end
end

local function UpdateAutoFarm()
    if not State.Running or not State.Features.autoFarm then
        return
    end

    if not State.IsAdmin then
        StopAutoFarm("AUTO FARM NÃO AUTORIZADO NESTA EXPERIÊNCIA")
        return
    end

    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if not character or not humanoid or humanoid.Health <= 0 or not root then
        StopAutoFarm("AUTO FARM PAUSADO: PERSONAGEM INDISPONÍVEL")
        return
    end

    local knife, equipped, exists = FindLocalKnife()

    if not exists then
        if State.AutoFarmHadKnife then
            State.AutoFarmMissingKnifeSince = State.AutoFarmMissingKnifeSince or os.clock()
            if os.clock() - State.AutoFarmMissingKnifeSince >= 0.55 then
                StopAutoFarm("KNIFE REMOVIDA — AUTO FARM DESLIGADO")
            end
        end
        return
    end

    State.AutoFarmHadKnife = true
    State.AutoFarmMissingKnifeSince = nil

    -- Wait for the Knife to be equipped; do not treat Backpack storage as an attack.
    if not equipped or not knife or knife.Parent ~= character then
        return
    end

    if knife.Enabled == false then
        return
    end

    local now = os.clock()
    if now - State.AutoFarmLastAction < CONFIG.AutoFarmInterval then
        return
    end

    local target = State.AutoFarmTarget
    local targetCharacter = target and target.Character
    local targetHumanoid = targetCharacter and targetCharacter:FindFirstChildOfClass("Humanoid")
    local targetRoot = targetCharacter and targetCharacter:FindFirstChild("HumanoidRootPart")

    if not target or target.Parent ~= Players
        or not targetHumanoid or targetHumanoid.Health <= 0
        or not targetRoot or not targetRoot:IsA("BasePart") then
        target = FindNearestFarmTarget()
        State.AutoFarmTarget = target
        targetCharacter = target and target.Character
        targetHumanoid = targetCharacter and targetCharacter:FindFirstChildOfClass("Humanoid")
        targetRoot = targetCharacter and targetCharacter:FindFirstChild("HumanoidRootPart")
    end

    if not target or not targetRoot or not targetCharacter then
        return
    end

    local distance = (root.Position - targetRoot.Position).Magnitude
    if distance > CONFIG.AutoFarmMaxDistance then
        State.AutoFarmTarget = nil
        return
    end

    -- Move behind the selected player and face them, then activate the equipped Knife.
    local behindPosition = (targetRoot.CFrame * CFrame.new(0, 0, CONFIG.AutoFarmBehindOffset)).Position
    local destination = CFrame.lookAt(behindPosition, targetRoot.Position)

    local moved = pcall(function()
        character:PivotTo(destination)
    end)

    if not moved then
        return
    end

    State.AutoFarmLastAction = now

    -- Tool:Activate() invokes the game's normal Tool activation path.
    -- Damage still depends on the experience's own Tool/server validation.
    pcall(function()
        knife:Activate()
    end)
end

--============================================================
-- 16. ROLE ALERT GUI - BOTH ROUND ROLES
--============================================================

local RoleAlertFrame = New("Frame", {
    Name = "RoleAlert",
    Size = UDim2.fromOffset(450, 112),
    AnchorPoint = Vector2.new(0.5, 0),
    Position = UDim2.new(0.5, 0, 0, 66),
    BackgroundColor3 = COLORS.Panel,
    BackgroundTransparency = 0.03,
    Visible = false,
    ZIndex = 600,
}, Screen)
Corner(RoleAlertFrame, 9)
local roleStroke = Stroke(RoleAlertFrame, COLORS.Bright, 1.4)
State.RoleAlertStroke = roleStroke

local alertHeader = Label(
    RoleAlertFrame,
    "ROUND ROLES DETECTED",
    UDim2.new(1, -20, 0, 20),
    UDim2.fromOffset(10, 4),
    Enum.Font.GothamBlack,
    COLORS.White
)
alertHeader.TextSize = 9
alertHeader.TextXAlignment = Enum.TextXAlignment.Center
alertHeader.ZIndex = 601

local function CreateRoleSlot(roleName, xPosition, accent)
    local card = New("Frame", {
        Name = roleName .. "Slot",
        Size = UDim2.fromOffset(212, 76),
        Position = UDim2.fromOffset(xPosition, 29),
        BackgroundColor3 = COLORS.Panel2,
        BorderSizePixel = 0,
        ZIndex = 601,
    }, RoleAlertFrame)
    Corner(card, 7)
    Stroke(card, accent, 0.8)

    local avatar = New("ImageLabel", {
        Name = "Avatar",
        Size = UDim2.fromOffset(56, 56),
        Position = UDim2.fromOffset(8, 10),
        BackgroundColor3 = COLORS.Background,
        Image = "",
        ScaleType = Enum.ScaleType.Crop,
        ZIndex = 602,
    }, card)
    Corner(avatar, 7)

    local title = Label(
        card,
        roleName,
        UDim2.new(1, -77, 0, 22),
        UDim2.fromOffset(72, 9),
        Enum.Font.GothamBlack,
        accent
    )
    title.TextSize = 11
    title.ZIndex = 603

    local playerName = Label(
        card,
        "AGUARDANDO...",
        UDim2.new(1, -77, 0, 28),
        UDim2.fromOffset(72, 32),
        Enum.Font.GothamBold,
        COLORS.White
    )
    playerName.TextSize = 9
    playerName.TextTruncate = Enum.TextTruncate.AtEnd
    playerName.ZIndex = 603

    return {
        Card = card,
        Avatar = avatar,
        Title = title,
        Name = playerName,
    }
end

State.RoleAlertSlots.ASSASSINO = CreateRoleSlot(
    "ASSASSINO",
    9,
    COLORS.Bright
)

State.RoleAlertSlots.SHERIFF = CreateRoleSlot(
    "SHERIFF",
    229,
    COLORS.Bright
)

State.RoleAlertFrame = RoleAlertFrame

--============================================================
-- 16A. LOCAL UTILITY HUD (TEN CLIENT-SIDE OPTIONS)
--============================================================

local UtilityHUD = New("Frame", {
    Name = "EightBitLocalUtilityHUD",
    Size = UDim2.fromOffset(245, 260),
    Position = UDim2.new(0, 12, 1, -154),
    BackgroundColor3 = COLORS.Background,
    BackgroundTransparency = 0.10,
    BorderSizePixel = 0,
    Visible = false,
    ZIndex = 700,
}, Screen)
Corner(UtilityHUD, 7)
Stroke(UtilityHUD, COLORS.Bright, 1)

local UtilityTitle = Label(
    UtilityHUD,
    "LOCAL STATUS",
    UDim2.new(1, -16, 0, 21),
    UDim2.fromOffset(8, 4),
    Enum.Font.GrenzeGotisch,
    COLORS.Bright
)
UtilityTitle.TextSize = 12
UtilityTitle.ZIndex = 701

local UtilityHUDText = Label(
    UtilityHUD,
    "",
    UDim2.new(1, -16, 1, -30),
    UDim2.fromOffset(8, 27),
    Enum.Font.GrenzeGotisch,
    COLORS.White
)
UtilityHUDText.TextSize = 11
UtilityHUDText.TextYAlignment = Enum.TextYAlignment.Top
UtilityHUDText.TextWrapped = true
UtilityHUDText.TextYAlignment = Enum.TextYAlignment.Top
UtilityHUDText.ZIndex = 701

State.UtilityHUD = UtilityHUD
State.UtilityHUDText = UtilityHUDText

-- Client-only module bus. Other sections of this LocalScript can request
-- a refresh without coupling themselves to each other's local functions.
local UpdateUtilityHUD

ClientModuleBus.Event:Connect(function(action)
    if action == "REFRESH_ESP" then
        UpdatePlayerESP()
    elseif action == "SCAN_ROLES" then
        ScanRoles()
    elseif action == "UPDATE_UTILITY_HUD" then
        if UpdateUtilityHUD then
            UpdateUtilityHUD(0)
        end
    end
end)

local function FormatDuration(seconds)
    seconds = math.max(0, math.floor(seconds))
    local hours = math.floor(seconds / 3600)
    local minutes = math.floor((seconds % 3600) / 60)
    local secs = seconds % 60
    if hours > 0 then
        return string.format("%02d:%02d:%02d", hours, minutes, secs)
    end
    return string.format("%02d:%02d", minutes, secs)
end

UpdateUtilityHUD = function(fpsValue)
    local features = State.Features
    local lines = {}

    if features.fpsCounter then
        table.insert(lines, string.format("FPS: %d", fpsValue or 0))
    end

    if features.pingCounter then
        local pingText = "N/A"
        local ok, ping = pcall(function()
            return LocalPlayer:GetNetworkPing()
        end)
        if ok and type(ping) == "number" then
            pingText = tostring(math.floor(ping * 1000 + 0.5)) .. " ms"
        end
        table.insert(lines, "PING: " .. pingText)
    end

    if features.clockWidget then
        table.insert(lines, "HORA: " .. os.date("%H:%M:%S"))
    end

    if features.sessionTimer then
        table.insert(lines, "SESSÃO: " .. FormatDuration(os.clock() - State.SessionStarted))
    end

    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if features.positionHUD then
        if root then
            local p = root.Position
            table.insert(lines, string.format("POS: %.0f / %.0f / %.0f", p.X, p.Y, p.Z))
        else
            table.insert(lines, "POS: --")
        end
    end

    if features.speedHUD then
        table.insert(lines, "SPEED: " .. (humanoid and tostring(math.floor(humanoid.WalkSpeed + 0.5)) or "--"))
    end

    if features.healthHUD then
        if humanoid then
            table.insert(lines, string.format("HP: %d / %d", math.floor(humanoid.Health), math.floor(humanoid.MaxHealth)))
        else
            table.insert(lines, "HP: --")
        end
    end

    if features.playerCountHUD then
        table.insert(lines, "PLAYERS: " .. tostring(#Players:GetPlayers()))
    end

    if features.cameraHUD then
        local camera = workspace.CurrentCamera
        table.insert(lines, "CAMERA FOV: " .. (camera and tostring(math.floor(camera.FieldOfView + 0.5)) or "--"))
    end

    local tool = character and character:FindFirstChildOfClass("Tool")
    if features.showCurrentTool then
        table.insert(lines, "TOOL: " .. (tool and tool.Name or "NONE"))
    end
    if features.showTeam then
        table.insert(lines, "TEAM: " .. (LocalPlayer.Team and LocalPlayer.Team.Name or "NONE"))
    end
    if features.showJumpPower then
        table.insert(lines, "JUMP: " .. (humanoid and tostring(math.floor(humanoid.JumpPower + 0.5)) or "--"))
    end
    if features.showMoveDirection then
        local direction = humanoid and humanoid.MoveDirection or Vector3.zero
        table.insert(lines, string.format("MOVE: %.2f / %.2f / %.2f", direction.X, direction.Y, direction.Z))
    end
    if features.showHumanoidState then
        local stateName = "--"
        if humanoid then
            local ok, value = pcall(function() return humanoid:GetState().Name end)
            if ok then stateName = value end
        end
        table.insert(lines, "STATE: " .. stateName)
    end
    if features.showRigType then
        local rig = humanoid and humanoid.RigType and humanoid.RigType.Name or "--"
        table.insert(lines, "RIG: " .. rig)
    end
    if features.showAccountAge then
        table.insert(lines, "ACCOUNT AGE: " .. tostring(LocalPlayer.AccountAge) .. " DAYS")
    end
    if features.showPlaceId then
        table.insert(lines, "PLACE: " .. tostring(game.PlaceId))
    end
    if features.showGameId then
        table.insert(lines, "GAME: " .. tostring(game.GameId))
    end
    if features.showTimeOfDay then
        table.insert(lines, "TIME OF DAY: " .. tostring(game:GetService("Lighting").TimeOfDay))
    end
    if features.showGravity then
        table.insert(lines, "GRAVITY: " .. tostring(math.floor(workspace.Gravity + 0.5)))
    end
    if features.showCameraMode then
        table.insert(lines, "CAMERA: " .. tostring(LocalPlayer.CameraMode.Name))
    end
    if features.showCameraZoom then
        local zoom = 0
        if root then
            local camera = workspace.CurrentCamera
            if camera then zoom = math.floor((camera.CFrame.Position - root.Position).Magnitude + 0.5) end
        end
        table.insert(lines, "ZOOM: " .. tostring(zoom))
    end
    if features.showToolStatus then
        table.insert(lines, "TOOL STATUS: " .. (tool and (tool.Enabled and "ENABLED" or "DISABLED") or "NO TOOL"))
    end
    if features.showServerTime then
        table.insert(lines, "SERVER TIME: " .. tostring(math.floor(workspace:GetServerTimeNow())))
    end

    UtilityHUD.Visible = #lines > 0
    UtilityHUDText.Text = table.concat(lines, "\n")
end

--============================================================
-- 17. UI / FEATURE STATE
--============================================================

local function SetFeature(id, enabled)
    if not State.IsAdmin and (
        id == "aimAssist" or id == "aimThroughWalls" or id == "noToolCooldown"
        or id == "espThroughWalls" or id == "speed" or id == "fly" or id == "noclip" or id == "godmode"
        or id == "autoFarm"
    ) then
        Notify("FUNÇÃO ADMINISTRATIVA: SOMENTE NO SEU JOGO")
        return false
    end

    local old = State.Features[id]
    State.Features[id] = enabled

    local ok, result = pcall(function()
        if id == "ghost" then
            if enabled then
                if not PlayGhostAnimation() then
                    State.Features.ghost = false
                    return false
                end
            else
                StopGhostAnimation(0.15)
                Notify("GHOST DESATIVADO")
            end
        elseif id == "aimAssist" then
            if not enabled then
                State.AimToggled = false
                State.CurrentAimTarget = nil
                State.LastAimAcquire = 0
            end
        elseif id == "noToolCooldown" then
            if not enabled then
                for tool, wasEnabled in pairs(State.OriginalToolEnabled) do
                    if tool and tool.Parent then
                        pcall(function() tool.Enabled = wasEnabled end)
                    end
                end
                table.clear(State.OriginalToolEnabled)
            end
        elseif id == "hideUIs" then
            HideGameUIs(enabled)
        elseif id == "hideChatOnly" or id == "hidePlayerListOnly"
            or id == "hideBackpackOnly" or id == "hideHealthOnly"
            or id == "hideEmotesOnly" then
            local coreMap = {
                hideChatOnly = Enum.CoreGuiType.Chat,
                hidePlayerListOnly = Enum.CoreGuiType.PlayerList,
                hideBackpackOnly = Enum.CoreGuiType.Backpack,
                hideHealthOnly = Enum.CoreGuiType.Health,
                hideEmotesOnly = Enum.CoreGuiType.EmotesMenu,
            }
            local coreType = coreMap[id]
            if coreType then
                if enabled then
                    if State.CoreGuiStates[coreType] == nil then
                        local ok, wasEnabled = pcall(function()
                            return StarterGui:GetCoreGuiEnabled(coreType)
                        end)
                        if ok then State.CoreGuiStates[coreType] = wasEnabled end
                    end
                    pcall(function() StarterGui:SetCoreGuiEnabled(coreType, false) end)
                else
                    local wasEnabled = State.CoreGuiStates[coreType]
                    if wasEnabled ~= nil then
                        pcall(function() StarterGui:SetCoreGuiEnabled(coreType, wasEnabled) end)
                        State.CoreGuiStates[coreType] = nil
                    end
                end
            end
        elseif id == "fovCircle" then
            FOVCircle.Visible = enabled
        elseif id == "crosshair" then
            Crosshair.Visible = enabled
        elseif id == "speed" then
            if not SetSpeed(enabled) then return false end
        elseif id == "fly" then
            if enabled then
                if not StartFly() then return false end
            else
                StopFly()
            end
        elseif id == "noclip" then
            if not SetNoclip(enabled) then return false end
        elseif id == "godmode" then
            if not ApplyGodmode(enabled) then return false end
        elseif id == "trail" then
            if not ApplyTrail(enabled) then return false end
        elseif id == "localInvisible" then
            if not SetLocalInvisibility(enabled) then return false end
        elseif id == "roleAlert" then
            if not enabled then
                RoleAlertFrame.Visible = false
            elseif not State.IsAdmin then
                return false
            end
        elseif id == "autoFarm" then
            if enabled then
                State.AutoFarmHadKnife = false
                State.AutoFarmMissingKnifeSince = nil
                State.AutoFarmTarget = nil
                State.AutoFarmLastAction = 0
                Notify("AUTO FARM ARMADO — AGUARDANDO KNIFE")
            else
                State.AutoFarmHadKnife = false
                State.AutoFarmMissingKnifeSince = nil
                State.AutoFarmTarget = nil
                State.AutoFarmLastAction = 0
            end
        elseif id == "espOnlyKiller" then
            UpdatePlayerESP()
        elseif id == "autoAnnounceRoles" then
            if enabled and TryAnnounceRolesInChat then
                TryAnnounceRolesInChat()
            end
        end
        return true
    end)

    if not ok or result == false then
        State.Features[id] = old
        return false
    end

    return true
end

--============================================================
-- 18. UI BUILD HELPERS
--============================================================

local function CreateSectionLabel(parent, text)
    local label = Label(parent, text, UDim2.new(1, -8, 0, 24), UDim2.fromOffset(0, 0), Enum.Font.GothamBold, COLORS.Bright)
    label.TextSize = 11
    return label
end

local function CreateActionButton(parent, text, callback)
    local button = New("TextButton", {
        Size = UDim2.new(1, -8, 0, 32),
        BackgroundColor3 = COLORS.Panel2,
        Text = text,
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBold,
        TextSize = 10,
        AutoButtonColor = false,
    }, parent)
    Corner(button, 6)
    Stroke(button, COLORS.Bright, 0.7)

    Connect(button.MouseEnter, function()
        Tween(button, 0.12, {BackgroundColor3 = COLORS.DeepPurple})
    end)
    Connect(button.MouseLeave, function()
        Tween(button, 0.12, {BackgroundColor3 = COLORS.Panel2})
    end)
    Connect(button.Activated, callback)
    return button
end

local function CreateToggleRow(parent, feature)
    local row = New("Frame", {
        Size = UDim2.new(1, -8, 0, 44),
        BackgroundColor3 = COLORS.Background,
        BorderSizePixel = 0,
    }, parent)
    Corner(row, 6)
    local rowStroke = Stroke(row, COLORS.DarkGray, 0.7)

    local title = Label(row, feature.Name, UDim2.new(1, -105, 0, 20), UDim2.fromOffset(10, 2), Enum.Font.GothamBold, COLORS.White)
    title.TextSize = 11

    local desc = Label(row, feature.Description, UDim2.new(1, -105, 0, 16), UDim2.fromOffset(10, 24), Enum.Font.Gotham, COLORS.Gray)
    desc.TextSize = 9

    local unlocked = IsUnlocked(feature.Level)
    local toggle = New("TextButton", {
        Size = UDim2.fromOffset(42, 20),
        Position = UDim2.new(1, -52, 0.5, -10),
        BackgroundColor3 = COLORS.Panel2,
        Text = unlocked and "" or "LOCK",
        TextColor3 = COLORS.Bright,
        Font = Enum.Font.GothamBold,
        TextSize = 8,
        AutoButtonColor = false,
    }, row)
    Corner(toggle, 20)

    local knob = New("Frame", {
        Size = UDim2.fromOffset(12, 12),
        Position = UDim2.fromOffset(4, 4),
        BackgroundColor3 = COLORS.White,
        BorderSizePixel = 0,
    }, toggle)
    Corner(knob, 20)

    local function Refresh()
        local active = State.Features[feature.Id]
        if not unlocked then
            toggle.Text = "LOCK"
            knob.Visible = false
            title.TextColor3 = COLORS.Gray
            rowStroke.Color = COLORS.DarkGray
            return
        end

        toggle.Text = ""
        knob.Visible = true
        Tween(toggle, 0.12, {BackgroundColor3 = active and COLORS.DeepPurple or COLORS.Panel2})
        Tween(knob, 0.12, {Position = active and UDim2.fromOffset(26, 4) or UDim2.fromOffset(4, 4)})
        title.TextColor3 = active and COLORS.White or COLORS.Gray
        rowStroke.Color = active and COLORS.Bright or COLORS.DarkGray
    end

    State.FeatureRefresh[feature.Id] = Refresh
    Refresh()

    Connect(toggle.Activated, function()
        if not unlocked then
            Notify("LICENÇA SUPERIOR NECESSÁRIA")
            return
        end

        local nextValue = not State.Features[feature.Id]
        if SetFeature(feature.Id, nextValue) then
            Refresh()
            Notify(feature.Name .. (nextValue and " ON" or " OFF"))
        else
            Refresh()
        end
    end)

    return row
end

local function CreateValueControl(parent, titleText, initial, minValue, maxValue, step, onChanged)
    local holder = New("Frame", {
        Size = UDim2.new(1, -8, 0, 42),
        BackgroundColor3 = COLORS.Background,
        BorderSizePixel = 0,
    }, parent)
    Corner(holder, 6)
    Stroke(holder, COLORS.DarkGray, 0.6)

    local title = Label(holder, titleText, UDim2.new(1, -120, 0, 20), UDim2.fromOffset(10, 2), Enum.Font.GothamBold, COLORS.White)
    title.TextSize = 10

    local valueLabel = Label(holder, tostring(initial), UDim2.fromOffset(70, 20), UDim2.new(1, -80, 0, 2), Enum.Font.Code, COLORS.Bright)
    valueLabel.TextXAlignment = Enum.TextXAlignment.Right
    valueLabel.TextSize = 10

    local minus = New("TextButton", {
        Size = UDim2.fromOffset(32, 20),
        Position = UDim2.new(1, -76, 0, 20),
        BackgroundColor3 = COLORS.Panel2,
        Text = "−",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBold,
        TextSize = 15,
    }, holder)
    Corner(minus, 5)

    local plus = New("TextButton", {
        Size = UDim2.fromOffset(32, 20),
        Position = UDim2.new(1, -38, 0, 20),
        BackgroundColor3 = COLORS.DeepPurple,
        Text = "+",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBold,
        TextSize = 15,
    }, holder)
    Corner(plus, 5)

    local current = initial
    local function SetValue(value)
        current = math.clamp(value, minValue, maxValue)
        valueLabel.Text = tostring(current)
        onChanged(current)
    end

    Connect(minus.Activated, function() SetValue(current - step) end)
    Connect(plus.Activated, function() SetValue(current + step) end)
    return holder, SetValue
end

--============================================================
-- 19. MAIN WINDOW AND CATALOGS
--============================================================

local function CreateMain()
    local Main = New("Frame", {
        Name = "CosmicMain",
        Size = UDim2.fromOffset(CONFIG.Width, CONFIG.Height),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        BackgroundColor3 = COLORS.Background,
        BorderSizePixel = 0,
        ClipsDescendants = true,
        ZIndex = 10,
    }, Screen)

    State.Main = Main
    Corner(Main, 10)
    State.MainStroke = Stroke(Main, COLORS.Purple, 1.5)
    State.MainScale = New("UIScale", {Scale = 1}, Main)

    local Header = New("Frame", {
        Size = UDim2.new(1, 0, 0, 54),
        BackgroundColor3 = COLORS.Panel,
        BorderSizePixel = 0,
        ZIndex = 11,
    }, Main)
    Corner(Header, 9)

    Label(Header, "8 BIT X", UDim2.fromOffset(240, 29), UDim2.fromOffset(17, 2), Enum.Font.Arcade, COLORS.White).TextSize = 18
    Label(Header, "MURDER MYSTERY  /  COSMIC ARCADE", UDim2.fromOffset(300, 15), UDim2.fromOffset(19, 32), Enum.Font.GothamBold, COLORS.Bright).TextSize = 8

    local licenseLabel = Label(Header, "LICENSE ACTIVE", UDim2.fromOffset(155, 20), UDim2.new(1, -202, 0, 17), Enum.Font.Code, COLORS.Gray)
    licenseLabel.TextXAlignment = Enum.TextXAlignment.Right
    licenseLabel.TextSize = 8
    State.LicenseLabel = licenseLabel

    local close = New("TextButton", {
        Size = UDim2.fromOffset(30, 30),
        Position = UDim2.new(1, -38, 0, 12),
        BackgroundColor3 = COLORS.DeepPurple,
        Text = "×",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBlack,
        TextSize = 21,
        AutoButtonColor = false,
        ZIndex = 13,
    }, Header)
    Corner(close, 6)
    Connect(close.Activated, function()
        Main.Visible = false
        State.MenuOpen = false
    end)

    -- Main panel drag region.
    local dragging = false
    local dragStart, startPosition
    Connect(Header.InputBegan, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPosition = Main.Position
        end
    end)
    Connect(UserInputService.InputChanged, function(input)
        if not dragging then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            local delta = input.Position - dragStart
            Main.Position = UDim2.new(startPosition.X.Scale, startPosition.X.Offset + delta.X, startPosition.Y.Scale, startPosition.Y.Offset + delta.Y)
        end
    end)
    Connect(UserInputService.InputEnded, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    -- Sidebar.
    local sidebar = New("Frame", {
        Size = UDim2.new(0, 146, 1, -62),
        Position = UDim2.fromOffset(7, 58),
        BackgroundColor3 = COLORS.Panel,
        BorderSizePixel = 0,
        ZIndex = 12,
    }, Main)
    Corner(sidebar, 7)
    Stroke(sidebar, COLORS.DeepPurple, 0.7)
    New("UIPadding", {
        PaddingTop = UDim.new(0, 9),
        PaddingLeft = UDim.new(0, 6),
        PaddingRight = UDim.new(0, 6),
    }, sidebar)
    New("UIListLayout", {
        Padding = UDim.new(0, 4),
        SortOrder = Enum.SortOrder.LayoutOrder,
    }, sidebar)

    local content = New("Frame", {
        Size = UDim2.new(1, -166, 1, -62),
        Position = UDim2.fromOffset(158, 58),
        BackgroundTransparency = 1,
        ZIndex = 12,
    }, Main)

    local selectedLabel = Label(content, "AUXILIO", UDim2.new(1, -10, 0, 26), UDim2.fromOffset(5, 0), Enum.Font.SciFi, COLORS.White)
    selectedLabel.TextSize = 17
    Label(content, "CONTROL CENTER  /  COSMIC ENGINE", UDim2.new(1, -10, 0, 13), UDim2.fromOffset(6, 25), Enum.Font.Gotham, COLORS.Gray).TextSize = 7

    local pages = {}
    State.Pages = pages

    local catalogNames = {"AUXILIO", "OP", "VISUAIS", "MOVIMENTO", "UTILITÁRIOS", "CONFIGURAÇÕES", "SUPORTE"}

    for _, name in ipairs(catalogNames) do
        local page = New("ScrollingFrame", {
            Name = "Page_" .. name,
            Size = UDim2.new(1, -4, 1, -45),
            Position = UDim2.fromOffset(0, 42),
            BackgroundColor3 = COLORS.Panel,
            BackgroundTransparency = 0.06,
            BorderSizePixel = 0,
            ScrollBarThickness = 2,
            ScrollBarImageColor3 = COLORS.Purple,
            CanvasSize = UDim2.new(0, 0, 0, 0),
            AutomaticCanvasSize = Enum.AutomaticSize.Y,
            ScrollingDirection = Enum.ScrollingDirection.Y,
            Active = true,
            Visible = false,
            ClipsDescendants = true,
            ZIndex = 14,
        }, content)
        Corner(page, 7)
        Stroke(page, COLORS.DeepPurple, 0.7)
        New("UIPadding", {
            PaddingTop = UDim.new(0, 5),
            PaddingBottom = UDim.new(0, 5),
            PaddingLeft = UDim.new(0, 5),
            PaddingRight = UDim.new(0, 5),
        }, page)
        New("UIListLayout", {
            Padding = UDim.new(0, 4),
            SortOrder = Enum.SortOrder.LayoutOrder,
        }, page)
        pages[name] = page
    end

    -- OP: character abilities.
    local op = pages.OP
    CreateSectionLabel(op, "HABILIDADES")
    CreateToggleRow(op, {Id = "ghost", Name = "GHOST", Description = "Reproduz repetidamente a animação 80315862997135", Level = 10})

    -- AUXILIO.
    local aux = pages.AUXILIO
    CreateSectionLabel(aux, "AIM ASSIST")
    CreateToggleRow(aux, {Id = "aimAssist", Name = "AIMBOT / AIM LOCK", Description = "Clique M2 para travar; clique M2 novamente para soltar", Level = 10})
    CreateToggleRow(aux, {Id = "aimThroughWalls", Name = "AIM ASSIST THROUGH WALLS", Description = "Mantém a seleção mesmo com obstrução", Level = 40})
    CreateToggleRow(aux, {Id = "aimTeamCheck", Name = "TEAM CHECK", Description = "Ignora jogadores do mesmo time", Level = 10})
    CreateToggleRow(aux, {Id = "aimHeadTarget", Name = "ALVO: HEAD", Description = "Prioriza Head; desligado usa RootPart", Level = 10})
    CreateToggleRow(aux, {Id = "aimPrediction", Name = "AIM PREDICTION", Description = "Compensa levemente o movimento do alvo", Level = 25})
    CreateToggleRow(aux, {Id = "noToolCooldown", Name = "NO TOOL COOLDOWN (LOCAL)", Description = "Reativa Tool local; segure M1 para repetir", Level = 40})
    CreateToggleRow(aux, {Id = "roleAlert", Name = "ROLE ALERT", Description = "Aviso de 3 segundos ao detectar papel", Level = 10})
    CreateToggleRow(aux, {Id = "hideUIs", Name = "HIDE GAME UIS", Description = "Esconde UIs do jogo, mantendo o COSMIC", Level = 10})
    CreateToggleRow(aux, {Id = "hideChatOnly", Name = "HIDE CHAT", Description = "Esconde somente o chat padrão", Level = 10})
    CreateToggleRow(aux, {Id = "hidePlayerListOnly", Name = "HIDE PLAYER LIST", Description = "Esconde somente a lista de jogadores", Level = 10})
    CreateToggleRow(aux, {Id = "hideBackpackOnly", Name = "HIDE BACKPACK", Description = "Esconde somente a hotbar padrão", Level = 10})
    CreateToggleRow(aux, {Id = "hideHealthOnly", Name = "HIDE HEALTH UI", Description = "Esconde somente a interface de vida", Level = 10})
    CreateToggleRow(aux, {Id = "hideEmotesOnly", Name = "HIDE EMOTES", Description = "Esconde somente o menu de emotes", Level = 10})
    CreateToggleRow(aux, {Id = "fovCircle", Name = "FOV CIRCLE", Description = "Círculo visual de seleção", Level = 10})
    CreateToggleRow(aux, {Id = "crosshair", Name = "CROSSHAIR", Description = "Mira central personalizada", Level = 10})
    CreateSectionLabel(aux, "KILLER TOOLS")
    CreateToggleRow(aux, {Id = "autoFarm", Name = "AUTO FARM KILLER", Description = "Ativa enquanto a Knife estiver equipada", Level = 40})
    CreateValueControl(aux, "TAMANHO DO FOV", State.FOVCircleSize, 80, 500, 10, function(value)
        State.FOVCircleSize = value
        FOVCircle.Size = UDim2.fromOffset(value, value)
    end)

    -- VISUAIS.
    local visual = pages.VISUAIS
    CreateSectionLabel(visual, "PLAYER ESP")
    CreateToggleRow(visual, {Id = "espBox", Name = "ESP BOX 2D", Description = "Quatro bordas ao redor do jogador", Level = 10})
    CreateToggleRow(visual, {Id = "espName", Name = "ESP NAME", Description = "Nome do jogador", Level = 10})
    CreateToggleRow(visual, {Id = "espDistance", Name = "ESP DISTANCE", Description = "Distância em studs", Level = 10})
    CreateToggleRow(visual, {Id = "espHealth", Name = "ESP HEALTH", Description = "Vida atual do jogador", Level = 10})
    CreateToggleRow(visual, {Id = "espRole", Name = "ROLE LABEL", Description = "Papel detectado nesta rodada", Level = 10})
    CreateToggleRow(visual, {Id = "espThroughWalls", Name = "ESP THROUGH WALLS", Description = "Visão através de paredes para teste administrativo", Level = 40})
    CreateToggleRow(visual, {Id = "espOnlyKiller", Name = "SOMENTE ASSASSINO", Description = "Exibe apenas jogadores identificados como Killer", Level = 10})

    -- ESP STYLE / COLOR CONTROLS.
    CreateSectionLabel(visual, "ESP STYLE PREVIEW")

    local espPreview = New("Frame", {
        Size = UDim2.new(1, -8, 0, 112),
        BackgroundColor3 = Color3.fromRGB(0, 0, 0),
        BorderSizePixel = 0,
    }, visual)
    Corner(espPreview, 7)
    Stroke(espPreview, COLORS.DeepPurple, 1)

    local previewTitle = Label(
        espPreview,
        "PLAYER_NAME  |  ASSASSINO",
        UDim2.fromOffset(190, 18),
        UDim2.fromOffset(12, 7),
        Enum.Font.Bodoni,
        COLORS.White
    )
    previewTitle.TextSize = 12

    local previewBox = New("Frame", {
        Size = UDim2.fromOffset(58, 72),
        Position = UDim2.fromOffset(16, 30),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
    }, espPreview)

    local previewEdges = {}
    for i = 1, 4 do
        previewEdges[i] = New("Frame", {
            BackgroundColor3 = State.ESPColor,
            BorderSizePixel = 0,
        }, previewBox)
    end

    previewEdges[1].Position = UDim2.fromOffset(0, 0)
    previewEdges[1].Size = UDim2.new(1, 0, 0, 2)
    previewEdges[2].Position = UDim2.new(0, 0, 1, -2)
    previewEdges[2].Size = UDim2.new(1, 0, 0, 2)
    previewEdges[3].Position = UDim2.fromOffset(0, 0)
    previewEdges[3].Size = UDim2.new(0, 2, 1, 0)
    previewEdges[4].Position = UDim2.new(1, -2, 0, 0)
    previewEdges[4].Size = UDim2.new(0, 2, 1, 0)

    local previewInfo = Label(
        espPreview,
        "HP 100/100\nDIST 18 STUDS",
        UDim2.fromOffset(145, 43),
        UDim2.fromOffset(88, 42),
        Enum.Font.Bodoni,
        COLORS.White
    )
    previewInfo.TextSize = 11
    previewInfo.TextYAlignment = Enum.TextYAlignment.Top

    local espColorButton
    espColorButton = CreateActionButton(
        visual,
        "ESP COLOR: " .. State.ESPColorName,
        function()
            State.ESPColorIndex = (State.ESPColorIndex % #ESP_COLOR_PRESETS) + 1
            local preset = ESP_COLOR_PRESETS[State.ESPColorIndex]
            State.ESPColorName = preset.Name
            State.ESPColor = preset.Color
            espColorButton.Text = "ESP COLOR: " .. State.ESPColorName

            for _, edge in ipairs(previewEdges) do
                edge.BackgroundColor3 = State.ESPColor
            end
            previewTitle.TextColor3 = State.ESPColor
            previewInfo.TextColor3 = State.ESPColor

            for _, data in pairs(State.PlayerESP) do
                if data.Edges then
                    for _, edge in ipairs(data.Edges) do
                        edge.BackgroundColor3 = State.ESPColor
                    end
                end
                if data.Info then
                    data.Info.TextColor3 = State.ESPColor
                end
            end
            UpdatePlayerESP()
            Notify("ESP COLOR: " .. State.ESPColorName)
        end
    )

    -- A simple showcase frame is only a visual preview; it does not affect players.
    CreateSectionLabel(visual, "ESP RANGE")
    CreateValueControl(visual, "DISTÂNCIA MÁXIMA", CONFIG.ESPMaxDistance or 2500, 100, 10000, 100, function(value)
        CONFIG.ESPMaxDistance = value
    end)

    -- MOVIMENTO.
    local movement = pages.MOVIMENTO
    CreateSectionLabel(movement, "MOVEMENT")
    CreateToggleRow(movement, {Id = "speed", Name = "SPEED", Description = "Velocidade local ajustável", Level = 25})
    CreateValueControl(movement, "WALK SPEED", State.SpeedValue, CONFIG.MinSpeed, CONFIG.MaxSpeed, 2, function(value)
        State.SpeedValue = value
        if State.Features.speed then SetSpeed(true) end
    end)
    CreateToggleRow(movement, {Id = "fly", Name = "FLY", Description = "WASD / SPACE para subir / CTRL para descer", Level = 40})
    CreateValueControl(movement, "FLY SPEED", State.FlySpeed, CONFIG.MinFlySpeed, CONFIG.MaxFlySpeed, 5, function(value)
        State.FlySpeed = value
    end)
    CreateToggleRow(movement, {Id = "noclip", Name = "INTANGIBILIDADE / NOCLIP", Description = "Desativa colisões localmente; não bloqueia dano do servidor", Level = 40})
    CreateToggleRow(movement, {Id = "godmode", Name = "GODMODE LOCAL", Description = "Teste visual; servidor pode sobrescrever", Level = 50})
    CreateToggleRow(movement, {Id = "trail", Name = "TRILHA ROXA", Description = "Efeito cosmético no personagem", Level = 10})
    CreateToggleRow(movement, {Id = "localInvisible", Name = "INVISIBILIDADE LOCAL", Description = "Oculta seu personagem somente na sua tela", Level = 10})
    CreateActionButton(movement, "TELEPORTAR PARA SPAWN", function()
        if TeleportToSpawn() then Notify("TELEPORTADO PARA O SPAWN") else Notify("SPAWN NÃO ENCONTRADO") end
    end)
    CreateActionButton(movement, "VOLTAR À POSIÇÃO ANTERIOR", function()
        if ReturnToPreviousPosition() then Notify("POSIÇÃO RESTAURADA") else Notify("NENHUMA POSIÇÃO SALVA") end
    end)

    -- UTILITÁRIOS: 15 additional local diagnostics. (25 new controls are distributed across AUXILIO and this page.)
    local utilities = pages["UTILITÁRIOS"]
    CreateSectionLabel(utilities, "HUD / DIAGNÓSTICO")

    local utilityFeatures = {
        {Id = "showCurrentTool", Name = "TOOL ATUAL", Description = "Nome da ferramenta equipada"},
        {Id = "showTeam", Name = "TEAM HUD", Description = "Equipe atual"},
        {Id = "showJumpPower", Name = "JUMP POWER HUD", Description = "Poder de pulo atual"},
        {Id = "showMoveDirection", Name = "MOVE DIRECTION", Description = "Direção de movimento"},
        {Id = "showHumanoidState", Name = "HUMANOID STATE", Description = "Estado atual do Humanoid"},
        {Id = "showRigType", Name = "RIG TYPE", Description = "R6 ou R15"},
        {Id = "showAccountAge", Name = "ACCOUNT AGE", Description = "Idade da conta em dias"},
        {Id = "showPlaceId", Name = "PLACE ID HUD", Description = "ID do lugar atual"},
        {Id = "showGameId", Name = "GAME ID HUD", Description = "ID da experiência"},
        {Id = "showTimeOfDay", Name = "TIME OF DAY", Description = "Horário configurado no mapa"},
        {Id = "showGravity", Name = "GRAVITY HUD", Description = "Gravidade do Workspace"},
        {Id = "showCameraMode", Name = "CAMERA MODE", Description = "Modo de câmera local"},
        {Id = "showCameraZoom", Name = "CAMERA ZOOM", Description = "Distância atual de zoom"},
        {Id = "showToolStatus", Name = "TOOL STATUS", Description = "Tool e estado Enabled"},
        {Id = "showServerTime", Name = "SERVER TIME", Description = "Tempo de servidor aproximado"},
    }

    for _, feature in ipairs(utilityFeatures) do
        feature.Level = 10
        CreateToggleRow(utilities, feature)
    end

    CreateActionButton(utilities, "ATUALIZAR HUD AGORA", function()
        ClientModuleBus:Fire("UPDATE_UTILITY_HUD")
        Notify("HUD ATUALIZADO")
    end)

    -- SUPORTE.
    local support = pages.SUPORTE
    CreateSectionLabel(support, "CENTRAL DE SUPORTE")

    local supportCard = New("Frame", {
        Size = UDim2.new(1, -8, 0, 116),
        BackgroundColor3 = COLORS.Background,
        BorderSizePixel = 0,
    }, support)
    Corner(supportCard, 8)
    Stroke(supportCard, COLORS.Bright, 1)

    local supportTitle = Label(
        supportCard,
        "8 BIT X  /  SUPORTE",
        UDim2.new(1, -18, 0, 27),
        UDim2.fromOffset(9, 8),
        Enum.Font.GrenzeGotisch,
        COLORS.Bright
    )
    supportTitle.TextSize = 14

    local supportMessage = Label(
        supportCard,
        "QualQuer Duvida Entre Em Contato Com EasyMoney!",
        UDim2.new(1, -18, 0, 58),
        UDim2.fromOffset(9, 39),
        Enum.Font.GrenzeGotisch,
        COLORS.White
    )
    supportMessage.TextSize = 13
    supportMessage.TextWrapped = true
    supportMessage.TextYAlignment = Enum.TextYAlignment.Top

    CreateActionButton(support, "MOSTRAR INFORMAÇÕES DE SUPORTE", function()
        Notify("QualQuer Duvida Entre Em Contato Com EasyMoney!")
    end)

    -- CONFIGURAÇÕES.
    local settings = pages["CONFIGURAÇÕES"]
    CreateSectionLabel(settings, "INTERFACE")
    CreateToggleRow(settings, {Id = "notifications", Name = "NOTIFICAÇÕES", Description = "Avisos do painel", Level = 10})
    CreateToggleRow(settings, {Id = "autoAnnounceRoles", Name = "ANUNCIAR PAPÉIS NO CHAT", Description = "Envia assassino e sheriff uma vez por rodada", Level = 10})
    CreateToggleRow(settings, {Id = "animatedBorder", Name = "BORDA ANIMADA", Description = "Animação leve do contorno", Level = 10})
    CreateToggleRow(settings, {Id = "transitions", Name = "ANIMAÇÕES DE TRANSIÇÃO", Description = "Transições ao trocar de catálogo", Level = 10})
    CreateSectionLabel(settings, "10 UTILITÁRIOS LOCAIS")
    CreateToggleRow(settings, {Id = "fpsCounter", Name = "FPS COUNTER", Description = "Mostra quadros por segundo", Level = 10})
    CreateToggleRow(settings, {Id = "pingCounter", Name = "PING MONITOR", Description = "Mostra latência aproximada", Level = 10})
    CreateToggleRow(settings, {Id = "clockWidget", Name = "RELÓGIO", Description = "Mostra a hora local", Level = 10})
    CreateToggleRow(settings, {Id = "sessionTimer", Name = "TEMPO DE SESSÃO", Description = "Conta o tempo desde a inicialização", Level = 10})
    CreateToggleRow(settings, {Id = "positionHUD", Name = "COORDENADAS", Description = "Mostra X, Y e Z do personagem", Level = 10})
    CreateToggleRow(settings, {Id = "speedHUD", Name = "SPEED HUD", Description = "Mostra WalkSpeed atual", Level = 10})
    CreateToggleRow(settings, {Id = "healthHUD", Name = "HEALTH HUD", Description = "Mostra vida e vida máxima", Level = 10})
    CreateToggleRow(settings, {Id = "playerCountHUD", Name = "PLAYER COUNT", Description = "Mostra jogadores na sessão", Level = 10})
    CreateToggleRow(settings, {Id = "cameraHUD", Name = "CAMERA INFO", Description = "Mostra o FOV atual da câmera", Level = 10})
    CreateToggleRow(settings, {Id = "lowEffects", Name = "LOW EFFECTS", Description = "Reduz a frequência das animações decorativas", Level = 10})

    CreateSectionLabel(settings, "AÇÕES RÁPIDAS")
    CreateActionButton(settings, "CENTRALIZAR PAINEL", function()
        if State.Main then
            Tween(State.Main, 0.18, {Position = UDim2.fromScale(0.5, 0.5)})
        end
    end)
    CreateActionButton(settings, "ATUALIZAR ESP", function()
        for _, data in pairs(State.PlayerESP) do
            HidePlayerESPData(data)
        end
        ClientModuleBus:Fire("REFRESH_ESP")
        Notify("ESP ATUALIZADA")
    end)
    CreateActionButton(settings, "RESTAURAR FOV DA CÂMERA", function()
        local camera = workspace.CurrentCamera
        if camera then
            camera.FieldOfView = State.OriginalCameraFOV or 70
            Notify("FOV DA CÂMERA RESTAURADO")
        end
    end)

    CreateSectionLabel(settings, "ATALHO")
    local keyButton = CreateActionButton(settings, "TECLA DO MENU: RIGHTCONTROL", function()
        State.WaitingForKey = true
        Notify("PRESSIONE UMA NOVA TECLA (ESC CANCELA)")
    end)
    State.MenuKeyButton = keyButton
    CreateActionButton(settings, "ENCERRAR SESSÃO", function()
        local modal = New("Frame", {
            Size = UDim2.fromOffset(285, 118),
            AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.fromScale(0.5, 0.5),
            BackgroundColor3 = COLORS.Panel,
            ZIndex = 200,
        }, Main)
        Corner(modal, 8)
        Stroke(modal, COLORS.Bright, 1)
        local q = Label(modal, "DESEJA ENCERRAR A SESSÃO?", UDim2.new(1, -20, 0, 42), UDim2.fromOffset(10, 6), Enum.Font.GothamBold, COLORS.White)
        q.TextXAlignment = Enum.TextXAlignment.Center
        q.ZIndex = 201
        local yes = New("TextButton", {
            Size = UDim2.fromOffset(112, 32),
            Position = UDim2.fromOffset(18, 70),
            BackgroundColor3 = COLORS.DeepPurple,
            Text = "CONFIRMAR",
            TextColor3 = COLORS.White,
            Font = Enum.Font.GothamBold,
            TextSize = 9,
            ZIndex = 202,
        }, modal)
        Corner(yes, 5)
        local no = New("TextButton", {
            Size = UDim2.fromOffset(112, 32),
            Position = UDim2.fromOffset(155, 70),
            BackgroundColor3 = COLORS.Panel2,
            Text = "CANCELAR",
            TextColor3 = COLORS.White,
            Font = Enum.Font.GothamBold,
            TextSize = 9,
            ZIndex = 202,
        }, modal)
        Corner(no, 5)
        Connect(no.Activated, function() modal:Destroy() end)
        Connect(yes.Activated, function()
            modal:Destroy()
            if State.Shutdown then State.Shutdown() end
        end)
    end)

    -- SIDEBAR BUTTONS.
    local icons = {
        AUXILIO = "◎",
        OP = "✦",
        VISUAIS = "◈",
        MOVIMENTO = "↗",
        ["UTILITÁRIOS"] = "✧",
        ["CONFIGURAÇÕES"] = "⚙",
        SUPORTE = "✉",
    }

    local function SelectTab(name)
        local previous = pages[State.SelectedTab]
        local nextPage = pages[name]
        if not nextPage then return end
        if previous and previous ~= nextPage then previous.Visible = false end
        State.SelectedTab = name
        selectedLabel.Text = name

        for tabName, button in pairs(State.TabButtons) do
            local active = tabName == name
            Tween(button, 0.13, {BackgroundColor3 = active and COLORS.DeepPurple or COLORS.Panel2})
            button.TextColor3 = active and COLORS.White or COLORS.Gray
        end

        nextPage.Visible = true
        if State.Features.transitions then
            nextPage.Position = UDim2.fromOffset(7, 42)
            Tween(nextPage, 0.16, {Position = UDim2.fromOffset(0, 42)})
        else
            nextPage.Position = UDim2.fromOffset(0, 42)
        end
    end

    for _, name in ipairs(catalogNames) do
        local button = New("TextButton", {
            Size = UDim2.new(1, -4, 0, 34),
            BackgroundColor3 = name == "AUXILIO" and COLORS.DeepPurple or COLORS.Panel2,
            Text = icons[name] .. "  " .. name,
            TextColor3 = name == "AUXILIO" and COLORS.White or COLORS.Gray,
            Font = Enum.Font.GothamBold,
            TextSize = 7,
            AutoButtonColor = false,
        }, sidebar)
        Corner(button, 5)
        State.TabButtons[name] = button
        Connect(button.Activated, function() SelectTab(name) end)
    end

    SelectTab("AUXILIO")
    Main.Visible = true
end

--============================================================
-- 20. FLOATING DEMON BUTTON - OUTSIDE MAIN WINDOW
--============================================================

local function CreateFloatingButton()
    -- Separate ScreenGui child: not parented to Main, so it remains visible
    -- when the menu is hidden. Compact 8 BIT X / MURDER MYSTERY arcade tag.
    local floating = New("TextButton", {
        Name = "Floating8BitXMurderMystery",
        Size = UDim2.fromOffset(198, 64),
        Position = UDim2.new(1, -218, 1, -92),
        BackgroundColor3 = COLORS.Panel,
        Text = "",
        AutoButtonColor = false,
        BorderSizePixel = 0,
        ZIndex = 800,
    }, Screen)

    State.Floating = floating
    Corner(floating, 11)
    local floatingStroke = Stroke(floating, COLORS.Bright, 1.8)

    local gradient = New("UIGradient", {
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Color3.fromRGB(35, 19, 55)),
            ColorSequenceKeypoint.new(0.55, Color3.fromRGB(17, 11, 27)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(8, 7, 13)),
        }),
        Rotation = 12,
    }, floating)

    -- Logo tile.
    local logoTile = New("Frame", {
        Name = "ArcadeLogoTile",
        Size = UDim2.fromOffset(52, 52),
        Position = UDim2.fromOffset(6, 6),
        BackgroundColor3 = Color3.fromRGB(37, 20, 58),
        BorderSizePixel = 0,
        ZIndex = 801,
    }, floating)
    Corner(logoTile, 8)
    Stroke(logoTile, Color3.fromRGB(145, 91, 212), 1)

    local logo = New("TextLabel", {
        Name = "ArcadeEmoji",
        Size = UDim2.fromScale(1, 1),
        Position = UDim2.fromScale(0, 0),
        BackgroundTransparency = 1,
        Text = "👾",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBlack,
        TextSize = 34,
        TextXAlignment = Enum.TextXAlignment.Center,
        TextYAlignment = Enum.TextYAlignment.Center,
        ZIndex = 802,
    }, logoTile)

    -- Branding stays visible beside the icon.
    local brand = New("TextLabel", {
        Name = "ArcadeBrand",
        Size = UDim2.fromOffset(128, 26),
        Position = UDim2.fromOffset(66, 8),
        BackgroundTransparency = 1,
        Text = "8 BIT X",
        TextColor3 = COLORS.White,
        Font = Enum.Font.Arcade,
        TextSize = 15,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
        ZIndex = 802,
    }, floating)

    local subtitle = New("TextLabel", {
        Name = "ArcadeSubtitle",
        Size = UDim2.fromOffset(128, 17),
        Position = UDim2.fromOffset(67, 34),
        BackgroundTransparency = 1,
        Text = "MURDER MYSTERY",
        TextColor3 = Color3.fromRGB(199, 157, 255),
        Font = Enum.Font.GothamBold,
        TextSize = 9,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
        ZIndex = 802,
    }, floating)

    local sparkle = New("TextLabel", {
        Size = UDim2.fromOffset(15, 15),
        Position = UDim2.new(1, -19, 0, 3),
        BackgroundTransparency = 1,
        Text = "✦",
        TextColor3 = COLORS.Bright,
        Font = Enum.Font.GothamBold,
        TextSize = 12,
        ZIndex = 803,
    }, floating)

    -- Dragging and clicking are separated. A click does not change Position.
    local dragging = false
    local moved = false
    local dragStart = nil
    local startAbsolute = nil
    local activeInputType = nil
    local DRAG_THRESHOLD = 7

    Connect(floating.InputBegan, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            moved = false
            dragStart = input.Position
            startAbsolute = floating.AbsolutePosition
            activeInputType = input.UserInputType
        end
    end)

    Connect(UserInputService.InputChanged, function(input)
        if not dragging then
            return
        end

        local pointerMove = input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        if not pointerMove then
            return
        end

        local delta = input.Position - dragStart
        if not moved and delta.Magnitude < DRAG_THRESHOLD then
            return
        end
        moved = true

        local camera = workspace.CurrentCamera
        local viewport = camera and camera.ViewportSize
        local targetX = startAbsolute.X + delta.X
        local targetY = startAbsolute.Y + delta.Y

        if viewport then
            local size = floating.AbsoluteSize
            targetX = math.clamp(targetX, 0, math.max(0, viewport.X - size.X))
            targetY = math.clamp(targetY, 0, math.max(0, viewport.Y - size.Y))
        end

        floating.Position = UDim2.fromOffset(targetX, targetY)
    end)

    Connect(UserInputService.InputEnded, function(input)
        if not dragging or input.UserInputType ~= activeInputType then
            return
        end

        dragging = false

        if not moved then
            -- Toggle menu only. Do not reposition on a normal click.
            State.MenuOpen = not State.MenuOpen
            if State.Main then
                State.Main.Visible = State.MenuOpen
            end
        end

        activeInputType = nil
        dragStart = nil
        startAbsolute = nil
        moved = false
    end)

    Connect(floating.MouseEnter, function()
        Tween(floating, 0.13, {
            BackgroundColor3 = Color3.fromRGB(37, 20, 58),
        })
        Tween(logoTile, 0.13, {
            BackgroundColor3 = Color3.fromRGB(54, 29, 82),
        })
        Tween(floatingStroke, 0.13, {Transparency = 0})
    end)

    Connect(floating.MouseLeave, function()
        Tween(floating, 0.13, {
            BackgroundColor3 = COLORS.Panel,
        })
        Tween(logoTile, 0.13, {
            BackgroundColor3 = Color3.fromRGB(37, 20, 58),
        })
    end)
end

--============================================================
-- 21. INPUT: MENU KEY / AIM TOGGLE M2 / SHIFT LOCK
--============================================================

Connect(UserInputService.InputBegan, function(input, processed)
    if State.WaitingForKey then
        if input.UserInputType == Enum.UserInputType.Keyboard then
            if input.KeyCode == Enum.KeyCode.Escape then
                State.WaitingForKey = false
                Notify("ALTERAÇÃO CANCELADA")
                return
            end

            State.MenuKey = input.KeyCode
            State.WaitingForKey = false

            if State.MenuKeyButton and State.MenuKeyButton.Parent then
                State.MenuKeyButton.Text = "TECLA DO MENU: " .. input.KeyCode.Name
            end

            Notify("ATALHO: " .. input.KeyCode.Name)
        end
        return
    end

    -- M2 toggle is handled before gameProcessed so Shift Lock and the
    -- default Roblox camera do not swallow the activation click.
    if input.UserInputType == Enum.UserInputType.MouseButton2
        and State.Features.aimAssist and State.IsAdmin then

        if State.AimToggled then
            State.AimToggled = false
            State.CurrentAimTarget = nil
            State.LastAimAcquire = 0
            Notify("AIMBOT DESATIVADO")
        else
            State.AimToggled = true
            State.LastAimAcquire = os.clock()
            State.CurrentAimTarget = FindAimTarget()
            Notify(State.CurrentAimTarget
                and ("AIMBOT: " .. State.CurrentAimTarget.DisplayName)
                or "AIMBOT ATIVO: PROCURANDO ALVO")
        end

        return
    end

    if processed then
        return
    end

    if input.KeyCode == State.MenuKey and State.Main then
        State.MenuOpen = not State.MenuOpen
        State.Main.Visible = State.MenuOpen
    end
end)

-- M2 is a toggle now: releasing the mouse button does not unlock.
-- The next MouseButton2 click is handled by InputBegan above.

--============================================================
-- 22. RUNTIME UPDATE LOOPS
--============================================================

local renderAccumulator = 0
local movementAccumulator = 0
local roleAccumulator = 0
local autoFarmAccumulator = 0
local fpsWindowElapsed = 0
local fpsFrameCount = 0
local currentFPS = 0

Connect(RunService.RenderStepped, function(deltaTime)
    if not State.Running then return end

    renderAccumulator += deltaTime
    movementAccumulator += deltaTime
    roleAccumulator += deltaTime
    autoFarmAccumulator += deltaTime
    fpsWindowElapsed += deltaTime
    fpsFrameCount += 1

    if fpsWindowElapsed >= 0.5 then
        currentFPS = math.floor(fpsFrameCount / math.max(fpsWindowElapsed, 0.001) + 0.5)
        fpsWindowElapsed = 0
        fpsFrameCount = 0
        UpdateUtilityHUD(currentFPS)
    end

    -- Permanent star animation. Low Effects lowers only its update frequency.
    local starInterval = State.Features.lowEffects and 0.35 or 0.125
    if renderAccumulator >= starInterval then
        renderAccumulator = 0
        for _, data in ipairs(State.Stars) do
            local star = data.Object
            if star and star.Parent then
                star.TextTransparency = 0.2 + math.abs(math.sin(os.clock() * 1.3 + data.Offset)) * 0.58
            end
        end
    end

    -- Aim assist is bound separately after Roblox's camera update below.
    -- This avoids the default camera overwriting the lock each frame.

    -- Smooth fly direction.
    if movementAccumulator >= CONFIG.MovementUpdateRate then
        movementAccumulator = 0

        if State.Features.fly and State.FlyVelocity and State.FlyVelocity.Parent then
            local camera = workspace.CurrentCamera
            local direction = Vector3.zero

            if camera then
                if UserInputService:IsKeyDown(Enum.KeyCode.W) then direction += camera.CFrame.LookVector end
                if UserInputService:IsKeyDown(Enum.KeyCode.S) then direction -= camera.CFrame.LookVector end
                if UserInputService:IsKeyDown(Enum.KeyCode.A) then direction -= camera.CFrame.RightVector end
                if UserInputService:IsKeyDown(Enum.KeyCode.D) then direction += camera.CFrame.RightVector end
                if UserInputService:IsKeyDown(Enum.KeyCode.Space) then direction += Vector3.yAxis end
                if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then direction -= Vector3.yAxis end
            end

            State.FlyVelocity.VectorVelocity = direction.Magnitude > 0
                and direction.Unit * State.FlySpeed
                or Vector3.zero
        end

    end

    -- ESP updates at a controlled rate. The overlay objects are created once
    -- per player and hidden immediately when projection/character state is invalid.
    if os.clock() - State.LastESPUpdate >= CONFIG.ESPUpdateRate then
        State.LastESPUpdate = os.clock()

        for player, data in pairs(State.PlayerESP) do
            if player.Parent ~= Players then
                HidePlayerESPData(data)
                RemovePlayerESP(player)
            end
        end

        UpdatePlayerESP()
    end

    -- Client-side Tool cooldown helper. It re-enables the equipped Tool and,
    -- while the player holds M1, repeats Tool:Activate at a conservative rate.
    -- A server-side weapon cooldown/validation can still reject activations.
    if State.Features.noToolCooldown and State.IsAdmin then
        local character = LocalPlayer.Character
        local equippedTool = character and character:FindFirstChildOfClass("Tool")
        if equippedTool then
            if State.OriginalToolEnabled[equippedTool] == nil then
                State.OriginalToolEnabled[equippedTool] = equippedTool.Enabled
            end
            if not equippedTool.Enabled then
                equippedTool.Enabled = true
            end
            if UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
                and os.clock() - State.LastToolRepeat >= CONFIG.ToolRepeatInterval then
                State.LastToolRepeat = os.clock()
                pcall(function() equippedTool:Activate() end)
            end
        end
    end

    -- Role scanning is separate and slower than the ESP renderer.
    if roleAccumulator >= CONFIG.RoleScanRate then
        roleAccumulator = 0
        ScanRoles()
    end

    -- Auto Farm runs at a low fixed rate instead of every rendered frame.
    if autoFarmAccumulator >= 0.12 then
        autoFarmAccumulator = 0
        if State.Features.autoFarm then
            UpdateAutoFarm()
        end
    end

    -- Animated border.
    if State.MainStroke and State.Features.animatedBorder then
        local pulse = (math.sin(os.clock() * 1.4) + 1) / 2
        State.MainStroke.Color = Color3.fromRGB(105 + pulse * 90, 65 + pulse * 55, 155 + pulse * 100)
    end
end)

-- Run after Roblox's camera controller. This keeps the selected character
-- centered without changing CameraType, so Shift Lock remains available.
local AIM_RENDER_BINDING = "CosmicDemonAimLock_" .. tostring(LocalPlayer.UserId)

pcall(function()
    RunService:UnbindFromRenderStep(AIM_RENDER_BINDING)
    RunService:BindToRenderStep(
        AIM_RENDER_BINDING,
        Enum.RenderPriority.Camera.Value + 1,
        function(deltaTime)
            if State.Running then
                UpdateAimAssist(deltaTime)
            end
        end
    )
end)

--============================================================
-- 23. SHUTDOWN / RESTORE
--============================================================

local function Shutdown()
    if not State.Running then return end
    State.Running = false

    State.AimToggled = false
    State.CurrentAimTarget = nil
    State.Features.ghost = false
    StopGhostAnimation(0)
    State.LastAimAcquire = 0
    State.Features.autoFarm = false
    State.AutoFarmTarget = nil
    State.AutoFarmHadKnife = false

    pcall(function()
        RunService:UnbindFromRenderStep(AIM_RENDER_BINDING)
    end)

    StopFly()
    for tool, wasEnabled in pairs(State.OriginalToolEnabled) do
        if tool and tool.Parent then
            pcall(function() tool.Enabled = wasEnabled end)
        end
    end
    table.clear(State.OriginalToolEnabled)
    if State.NoclipConnection then
        State.NoclipConnection:Disconnect()
        State.NoclipConnection = nil
    end
    RestoreNoclip()
    RestoreSpeed()
    if State.Humanoid and State.Humanoid.Parent then
        if State.OriginalJumpPower then State.Humanoid.JumpPower = State.OriginalJumpPower end
        if State.OriginalJumpHeight then State.Humanoid.JumpHeight = State.OriginalJumpHeight end
    end
    ClearRoleCache()

    if State.Features.hideUIs or next(State.CoreGuiStates) ~= nil
        or next(State.HiddenScreenGuis) ~= nil then
        HideGameUIs(false)
    end

    ApplyTrail(false)
    if SetLocalInvisibility then
        pcall(function() SetLocalInvisibility(false) end)
    end

    if State.Humanoid and State.Humanoid.Parent and State.OriginalMaxHealth then
        State.Humanoid.MaxHealth = State.OriginalMaxHealth
    end

    if State.OriginalCameraFOV and workspace.CurrentCamera then
        workspace.CurrentCamera.FieldOfView = State.OriginalCameraFOV
    end

    for player in pairs(State.PlayerESP) do
        RemovePlayerESP(player)
    end

    if State.HideGuiConnection then
        State.HideGuiConnection:Disconnect()
        State.HideGuiConnection = nil
    end

    for _, playerConnections in pairs(State.PlayerConnections) do
        for _, connection in ipairs(playerConnections) do
            if connection and connection.Connected then
                connection:Disconnect()
            end
        end
    end
    table.clear(State.PlayerConnections)

    for _, connection in ipairs(State.Connections) do
        if connection and connection.Connected then
            connection:Disconnect()
        end
    end
    table.clear(State.Connections)

    if Screen then Screen:Destroy() end
    State.Licensed = false
end

State.Shutdown = Shutdown

--============================================================
-- 24. LICENSE SCREEN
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
        Size = UDim2.fromOffset(385, 260),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        BackgroundColor3 = COLORS.Panel,
        BorderSizePixel = 0,
        ZIndex = 301,
    }, frame)
    Corner(card, 10)
    Stroke(card, COLORS.Bright, 1.4)

    local title = Label(card, "8 BIT X", UDim2.new(1, -30, 0, 42), UDim2.fromOffset(15, 12), Enum.Font.Arcade, COLORS.White)
    title.TextSize = 24
    title.TextXAlignment = Enum.TextXAlignment.Center

    local subtitle = Label(card, "MURDER MYSTERY LICENSE SYSTEM", UDim2.new(1, -30, 0, 20), UDim2.fromOffset(15, 53), Enum.Font.GothamBold, COLORS.Bright)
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
    Stroke(input, COLORS.Purple, 1)

    local errorLabel = Label(card, "", UDim2.new(1, -30, 0, 20), UDim2.fromOffset(15, 139), Enum.Font.Gotham, COLORS.Bright)
    errorLabel.TextSize = 9
    errorLabel.TextXAlignment = Enum.TextXAlignment.Center

    local activate = New("TextButton", {
        Size = UDim2.new(1, -40, 0, 43),
        Position = UDim2.fromOffset(20, 172),
        BackgroundColor3 = COLORS.DeepPurple,
        Text = "ATIVAR LICENÇA",
        TextColor3 = COLORS.White,
        Font = Enum.Font.GothamBlack,
        TextSize = 10,
        AutoButtonColor = false,
        ZIndex = 302,
    }, card)
    Corner(activate, 6)
    Stroke(activate, COLORS.Purple, 0.8)

    local activating = false
    local function ActivateLicense()
        if activating or State.Licensed then return end
        activating = true

        local key = string.upper(string.gsub(input.Text, "%s+", ""))
        local points, duration, category

        if key == MASTER_KEY then
            if State.UsedKeys[key] then
                errorLabel.Text = "KEY JÁ UTILIZADA NESTA SESSÃO"
                activating = false
                return
            end
            points, category = 50, "MASTER"
        else
            local data = KEY_DATABASE[key]
            if not data then
                errorLabel.Text = "LICENÇA INVÁLIDA"
                activating = false
                return
            end
            if State.UsedKeys[key] then
                errorLabel.Text = "KEY JÁ UTILIZADA NESTA SESSÃO"
                activating = false
                return
            end
            points = data.Points
            duration = data.Duration
            category = data.Category
        end

        State.UsedKeys[key] = true
        State.LicensePoints = points
        State.LicenseType = category
        -- Client-local countdown. It is not stored in a DataStore and resets if the client leaves.
        State.Expiration = duration and (os.time() + duration) or nil
        State.Licensed = true

        Tween(card, 0.18, {BackgroundTransparency = 1})
        task.wait(0.2)
        if frame.Parent then frame:Destroy() end

        CreateMain()
        CreateFloatingButton()

        -- First round-role scan immediately after the UI exists.
        task.defer(ScanRoles)

        if not State.IsAdmin then
            Notify("MODO VISUAL: FUNÇÕES ADMINISTRATIVAS BLOQUEADAS")
        else
            Notify("8 BIT X MURDER MYSTERY — V1 BETA")
        end

        task.spawn(function()
            while State.Running and State.Expiration do
                local remaining = State.Expiration - os.time()
                if remaining <= 0 then
                    Notify("LICENÇA EXPIRADA")
                    task.wait(0.25)
                    Shutdown()
                    return
                end

                local hours = math.floor(remaining / 3600)
                local minutes = math.floor((remaining % 3600) / 60)
                local seconds = remaining % 60

                if State.LicenseLabel and State.LicenseLabel.Parent then
                    State.LicenseLabel.Text = string.format("%02d:%02d:%02d", hours, minutes, seconds)
                end
                task.wait(1)
            end
        end)
    end

    Connect(activate.Activated, ActivateLicense)
    Connect(input.FocusLost, function(enterPressed)
        if enterPressed then ActivateLicense() end
    end)
end

--============================================================
-- 25. LOADING SCREEN
--============================================================

local function CreateLoadingScreen()
    local loader = New("Frame", {
        Name = "EightBitLoading",
        Size = UDim2.fromScale(1, 1),
        BackgroundColor3 = COLORS.Background,
        BackgroundTransparency = 0.03,
        BorderSizePixel = 0,
        ZIndex = 900,
    }, Screen)

    local card = New("Frame", {
        Size = UDim2.fromOffset(340, 158),
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        BackgroundColor3 = COLORS.Panel,
        BorderSizePixel = 0,
        ZIndex = 901,
    }, loader)
    Corner(card, 10)
    Stroke(card, COLORS.Bright, 1.3)

    local title = Label(card, "8 BIT X", UDim2.new(1, -24, 0, 36), UDim2.fromOffset(12, 13), Enum.Font.Bodoni, COLORS.White)
    title.TextSize = 25
    title.TextXAlignment = Enum.TextXAlignment.Center
    title.ZIndex = 902

    local subtitle = Label(card, "MURDER MYSTERY  /  V1 BETA", UDim2.new(1, -24, 0, 18), UDim2.fromOffset(12, 49), Enum.Font.Bodoni, COLORS.Bright)
    subtitle.TextSize = 12
    subtitle.TextXAlignment = Enum.TextXAlignment.Center
    subtitle.ZIndex = 902

    local status = Label(card, "CARREGANDO INTERFACE...", UDim2.new(1, -30, 0, 18), UDim2.fromOffset(15, 77), Enum.Font.Bodoni, COLORS.Gray)
    status.TextSize = 11
    status.TextXAlignment = Enum.TextXAlignment.Center
    status.ZIndex = 902

    local track = New("Frame", {
        Size = UDim2.new(1, -40, 0, 7),
        Position = UDim2.fromOffset(20, 111),
        BackgroundColor3 = COLORS.Panel3,
        BorderSizePixel = 0,
        ZIndex = 902,
    }, card)
    Corner(track, 8)

    local fill = New("Frame", {
        Size = UDim2.fromScale(0, 1),
        BackgroundColor3 = COLORS.Bright,
        BorderSizePixel = 0,
        ZIndex = 903,
    }, track)
    Corner(fill, 8)

    local percent = Label(card, "0%", UDim2.fromOffset(50, 17), UDim2.new(1, -62, 0, 124), Enum.Font.Bodoni, COLORS.White)
    percent.TextSize = 11
    percent.TextXAlignment = Enum.TextXAlignment.Right
    percent.ZIndex = 903

    local stages = {
        "CARREGANDO INTERFACE...",
        "INICIALIZANDO CATÁLOGOS...",
        "CARREGANDO ESTRELAS...",
        "VERIFICANDO LICENÇA LOCAL...",
        "FINALIZANDO...",
    }

    for index, stage in ipairs(stages) do
        if not State.Running then break end
        status.Text = stage
        local amount = index / #stages
        Tween(fill, 0.28, {Size = UDim2.fromScale(amount, 1)})
        percent.Text = tostring(math.floor(amount * 100)) .. "%"
        task.wait(0.20)
    end

    Tween(loader, 0.18, {BackgroundTransparency = 1})
    Tween(card, 0.18, {BackgroundTransparency = 1})
    task.wait(0.20)
    if loader.Parent then loader:Destroy() end
end

--============================================================
-- 26. INITIALIZE
--============================================================

task.spawn(function()
    CreateLoadingScreen()
    if State.Running then
        CreateLicenseScreen()
    end
end)

--============================================================
-- END 8 BIT X MURDER MYSTERY - COSMIC DEMON V1 BETA PLUS 25
--============================================================
