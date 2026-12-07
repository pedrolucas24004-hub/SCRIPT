--[[
============================================================
              8 BIT X MURDER MYSTERY - COSMIC DEMON V1 BETA SERIF BOLD
                    SINGLE LOCALSCRIPT
============================================================
Place: StarterPlayer > StarterPlayerScripts

DESIGNED FOR YOUR OWN ROBLOX EXPERIENCE.

Included:
- Pure black/purple/white compact UI, Serif Bold typography, left sidebar and internal scrolling
- Independent draggable floating 👺 button
- Permanent lightweight star background
- Player ESP: 2D box, name, distance, health, role label, all white, optional Killer-only filter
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
- Local demo keys: 1 / 7 / 30 days / lifetime

AUTHORIZATION:
The local interface and local test controls are enabled when
PlaceId OR GameId matches 142823291. No creator-name check is used.
This is a client-side gate, not secure server authentication.
The Roblox server can still reject or correct client-side changes.

LIMITATIONS:
- One LocalScript cannot force server-authoritative movement,
  health, damage immunity, or collision rules. Server systems may correct client changes.
- INTANGIBILIDADE / NOCLIP disables local character collisions; it is not server-side invulnerability.
- Role scanning checks replicated Tool names/attributes in Character and Backpack.
  It cannot inspect private inventories or server-only role data that the client does not receive.
- Auto Farm uses local character PivotTo and Tool:Activate; server movement/damage validation may reject either action.
- Automatic role chat requires the TextChatService RBXGeneral (or another TextChannel) to be available.
- Local keys are demonstrative, stored only in client memory, and are not secure licenses.
  Their countdown runs locally while this client session is active; leaving resets the local demo state.
- No tracer is implemented.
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
    Version = "V1 BETA - 8 BIT X MURDER MYSTERY ARCADE",

    -- Accepts the supplied PlaceId or UniverseId.
    AllowedExperienceId = 142823291,

    Width = 525, -- fixed compact layout; no expand/compact toggle
    Height = 355,

    MenuKey = Enum.KeyCode.RightControl,
    StarCount = 30,

    ESPUpdateRate = 1 / 30, -- stable 30 Hz overlay refresh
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
