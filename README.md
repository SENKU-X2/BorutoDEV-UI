# BorutoDEV-UI
A modern, customizable Roblox UI library with a premium glassmorphism design.

BorutoDEV UI Library

A modern and customizable Roblox UI library featuring a premium dark glassmorphism interface.

Features

- Draggable window
- Modern sidebar
- Multiple tabs
- Sections
- Buttons
- Toggles
- Sliders (planned)
- Dropdowns (planned)
- Keybinds (planned)
- Notifications (planned)
- Custom themes (planned)
- Smooth animations

Installation

Install the BorutoDEV UI ModuleScript in ReplicatedStorage.

Name the ModuleScript:

"Library"

Place it inside a folder named:

"BorutoDEV"

Usage

local Library = require(
    game:GetService("ReplicatedStorage")
        .BorutoDEV.Library
)

local Window = Library:CreateWindow({
    Name = "My Project",
    Subtitle = "Powered by BorutoDEV"
})

local Tab = Window:CreateTab("Main", "⌂")

local Section = Tab:CreateSection("General")

Section:CreateButton({
    Name = "Example",
    Callback = function()
        print("Hello World!")
    end
})

Developer

BorutoDEV

Version

1.0.0

License

MIT
