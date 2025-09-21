if not game:IsLoaded() then game.Loaded:Wait() end

local CoreGui = game:GetService("CoreGui")
if CoreGui:FindFirstChild("XoXHub") then CoreGui.XoXHub:Destroy() end

local XoXHub = Instance.new("ScreenGui")
XoXHub.Name = "XoXHub"
XoXHub.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
XoXHub.Parent = CoreGui

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 300, 0, 200)
MainFrame.Position = UDim2.new(0.5, -150, 0.5, -100)
MainFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 45)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = XoXHub

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Position = UDim2.new(0, 0, 0, 0)
Title.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
Title.Text = "XoX Hub"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 18
Title.Parent = MainFrame

local PriceText = Instance.new("TextLabel")
PriceText.Size = UDim2.new(1, 0, 0, 40)
PriceText.Position = UDim2.new(0, 0, 0, 50)
PriceText.BackgroundTransparency = 1
PriceText.Text = "ONLY 20 ROBUX"
PriceText.TextColor3 = Color3.fromRGB(255, 255, 255)
PriceText.Font = Enum.Font.Gotham
PriceText.TextSize = 16
PriceText.Parent = MainFrame

local BuyPrompt = Instance.new("TextLabel")
BuyPrompt.Size = UDim2.new(1, 0, 0, 30)
BuyPrompt.Position = UDim2.new(0, 0, 0, 90)
BuyPrompt.BackgroundTransparency = 1
BuyPrompt.Text = "buy gamepass for unlock script"
BuyPrompt.TextColor3 = Color3.fromRGB(255, 165, 0)
BuyPrompt.Font = Enum.Font.Gotham
BuyPrompt.TextSize = 14
BuyPrompt.Visible = false
BuyPrompt.Parent = MainFrame

local CopyButton = Instance.new("TextButton")
CopyButton.Size = UDim2.new(0.8, 0, 0, 40)
CopyButton.Position = UDim2.new(0.1, 0, 0, 140)
CopyButton.BackgroundColor3 = Color3.fromRGB(0, 120, 215)
CopyButton.Text = "COPY LINK"
CopyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CopyButton.Font = Enum.Font.GothamBold
CopyButton.TextSize = 14
CopyButton.Parent = MainFrame

CopyButton.MouseButton1Click:Connect(function()
    if CopyButton.Text == "COPY LINK" then
        BuyPrompt.Visible = true
        CopyButton.Text = "BUY NOW"
    else
        pcall(function()
            setclipboard("https://www.roblox.com/game-pass/1481172034/BEST-SCRIPT")
            CopyButton.Text = "COPIED!"
            wait(1)
            CopyButton.Text = "BUY NOW"
        end)
    end
end)
