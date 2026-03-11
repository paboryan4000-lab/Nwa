

local AutoFarm = false


local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local StartButton = Instance.new("TextButton")
local StopButton = Instance.new("TextButton")

ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

Frame.Parent = ScreenGui
Frame.Size = UDim2.new(0,200,0,120)
Frame.Position = UDim2.new(0,20,0,200)
Frame.BackgroundColor3 = Color3.fromRGB(20,20,20)

StartButton.Parent = Frame
StartButton.Size = UDim2.new(0,160,0,40)
StartButton.Position = UDim2.new(0,20,0,20)
StartButton.Text = "START AUTO FARM"

StopButton.Parent = Frame
StopButton.Size = UDim2.new(0,160,0,40)
StopButton.Position = UDim2.new(0,20,0,70)
StopButton.Text = "STOP AUTO FARM"


function getEnemy()
    local enemies = workspace:FindFirstChild("Enemies")
    if enemies then
        for i,v in pairs(enemies:GetChildren()) do
            if v:FindFirstChild("Humanoid") then
                if v.Humanoid.Health > 0 then
                    return v
                end
            end
        end
    end
end


function startFarm()

    spawn(function()
        while AutoFarm do

            local enemy = getEnemy()

            if enemy then

                local player = game.Players.LocalPlayer.Character
                local hrp = player:FindFirstChild("HumanoidRootPart")

                if hrp then
                    hrp.CFrame = enemy.HumanoidRootPart.CFrame * CFrame.new(0,0,3)
                end

                -- exemplo de ataque
                game:GetService("VirtualInputManager"):SendMouseButtonEvent(0,0,0,true,game,0)
                wait(0.1)
                game:GetService("VirtualInputManager"):SendMouseButtonEvent(0,0,0,false,game,0)

            end

            wait(0.3)

        end
    end)

end


StartButton.MouseButton1Click:Connect(function()
    AutoFarm = true
    startFarm()
end)

StopButton.MouseButton1Click:Connect(function()
    AutoFarm = false
end)
