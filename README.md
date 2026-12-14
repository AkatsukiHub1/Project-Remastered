local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
if CoreGui:FindFirstChild("MaintenanceScreen") then CoreGui.MaintenanceScreen:Destroy() end
local gui = Instance.new("ScreenGui")
gui.Name = "MaintenanceScreen" gui.IgnoreGuiInset = true gui.ResetOnSpawn = false gui.DisplayOrder = 0 gui.Parent = CoreGui
local background = Instance.new("Frame")
background.Size = UDim2.new(1, 0, 1, 0) background.BackgroundColor3 = Color3.fromRGB(5, 5, 5) background.ZIndex = 0 background.Parent = gui
local gradient = Instance.new("UIGradient")
gradient.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, Color3.fromRGB(20, 0, 0)), ColorSequenceKeypoint.new(0.5, Color3.fromRGB(5, 5, 5)), ColorSequenceKeypoint.new(1, Color3.fromRGB(25, 20, 0))})
gradient.Rotation = 45 gradient.Parent = background
local topLine = Instance.new("Frame")
topLine.Size = UDim2.new(1, 0, 0, 3) topLine.BackgroundColor3 = Color3.fromRGB(200, 0, 0) topLine.BorderSizePixel = 0 topLine.ZIndex = 1 topLine.Parent = background
local topLineGradient = Instance.new("UIGradient")
topLineGradient.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, Color3.fromRGB(200, 0, 0)), ColorSequenceKeypoint.new(0.5, Color3.fromRGB(200, 0, 0)), ColorSequenceKeypoint.new(0.5, Color3.fromRGB(255, 200, 0)), ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 200, 0))})
topLineGradient.Parent = topLine
local bottomLine = Instance.new("Frame")
bottomLine.Size = UDim2.new(1, 0, 0, 3) bottomLine.Position = UDim2.new(0, 0, 1, -3) bottomLine.BackgroundColor3 = Color3.fromRGB(200, 0, 0) bottomLine.BorderSizePixel = 0 bottomLine.ZIndex = 1 bottomLine.Parent = background
local bottomLineGradient = Instance.new("UIGradient")
bottomLineGradient.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, Color3.fromRGB(200, 0, 0)), ColorSequenceKeypoint.new(0.5, Color3.fromRGB(200, 0, 0)), ColorSequenceKeypoint.new(0.5, Color3.fromRGB(255, 200, 0)), ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 200, 0))})
bottomLineGradient.Parent = bottomLine
local closeButtonContainer = Instance.new("Frame")
closeButtonContainer.Size = UDim2.new(0, 50, 0, 50) closeButtonContainer.Position = UDim2.new(1, -70, 0, 20) closeButtonContainer.BackgroundColor3 = Color3.fromRGB(200, 0, 0) closeButtonContainer.BorderSizePixel = 0 closeButtonContainer.ZIndex = 10 closeButtonContainer.Parent = background
local closeButtonCorner = Instance.new("UICorner")
closeButtonCorner.CornerRadius = UDim.new(0, 12) closeButtonCorner.Parent = closeButtonContainer
local closeButton = Instance.new("TextButton")
closeButton.Size = UDim2.new(1, 0, 1, 0) closeButton.BackgroundTransparency = 1 closeButton.Text = "X" closeButton.TextColor3 = Color3.fromRGB(255, 255, 255) closeButton.TextScaled = true closeButton.Font = Enum.Font.GothamBold closeButton.ZIndex = 11 closeButton.Parent = closeButtonContainer
closeButton.MouseButton1Click:Connect(function() gui:Destroy() end)
closeButton.MouseEnter:Connect(function() TweenService:Create(closeButtonContainer, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 50, 50)}):Play() end)
closeButton.MouseLeave:Connect(function() TweenService:Create(closeButtonContainer, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(200, 0, 0)}):Play() end)
local container = Instance.new("Frame")
container.BackgroundColor3 = Color3.fromRGB(10, 10, 10) container.BorderSizePixel = 0 container.ZIndex = 2 container.ClipsDescendants = true container.Parent = background
local containerCorner = Instance.new("UICorner")
containerCorner.CornerRadius = UDim.new(0, 16) containerCorner.Parent = container
local containerStroke = Instance.new("UIStroke")
containerStroke.Color = Color3.fromRGB(200, 0, 0) containerStroke.Thickness = 2 containerStroke.Parent = container
local containerStrokeGradient = Instance.new("UIGradient")
containerStrokeGradient.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, Color3.fromRGB(200, 0, 0)), ColorSequenceKeypoint.new(0.5, Color3.fromRGB(200, 0, 0)), ColorSequenceKeypoint.new(0.5, Color3.fromRGB(255, 200, 0)), ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 200, 0))})
containerStrokeGradient.Parent = containerStroke
local header = Instance.new("Frame")
header.BackgroundColor3 = Color3.fromRGB(15, 15, 15) header.BorderSizePixel = 0 header.ZIndex = 3 header.ClipsDescendants = true header.Parent = container
local headerCorner = Instance.new("UICorner")
headerCorner.CornerRadius = UDim.new(0, 16) headerCorner.Parent = header
local headerLayout = Instance.new("UIListLayout")
headerLayout.FillDirection = Enum.FillDirection.Horizontal headerLayout.Padding = UDim.new(0, 25) headerLayout.VerticalAlignment = Enum.VerticalAlignment.Center headerLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center headerLayout.Parent = header
local logo = Instance.new("ImageLabel")
logo.BackgroundTransparency = 1 logo.Image = "rbxassetid://6390505386" logo.ZIndex = 4 logo.Parent = header
local serverName = Instance.new("TextLabel")
serverName.BackgroundTransparency = 1 serverName.TextScaled = true serverName.Font = Enum.Font.GothamBold serverName.TextColor3 = Color3.fromRGB(255, 255, 255) serverName.Text = "AKATSUKI HUB" serverName.ZIndex = 4 serverName.Parent = header
local serverNameStroke = Instance.new("UIStroke")
serverNameStroke.Color = Color3.fromRGB(200, 0, 0) serverNameStroke.Thickness = 1 serverNameStroke.Parent = serverName
local headerDivider = Instance.new("Frame")
headerDivider.BackgroundColor3 = Color3.fromRGB(80, 80, 80) headerDivider.BorderSizePixel = 0 headerDivider.ZIndex = 4 headerDivider.Parent = header
local goldLogo = Instance.new("ImageLabel")
goldLogo.BackgroundTransparency = 1 goldLogo.Image = "rbxassetid://83247386833105" goldLogo.ZIndex = 4 goldLogo.Parent = header
local goldName = Instance.new("TextLabel")
goldName.BackgroundTransparency = 1 goldName.TextScaled = true goldName.Font = Enum.Font.GothamBold goldName.TextColor3 = Color3.fromRGB(255, 255, 255) goldName.Text = "GOLD HUB" goldName.ZIndex = 4 goldName.Parent = header
local goldNameStroke = Instance.new("UIStroke")
goldNameStroke.Color = Color3.fromRGB(255, 200, 0) goldNameStroke.Thickness = 1 goldNameStroke.Parent = goldName
local messagesContainer = Instance.new("ScrollingFrame")
messagesContainer.BackgroundTransparency = 1 messagesContainer.BorderSizePixel = 0 messagesContainer.ZIndex = 3 messagesContainer.ScrollBarThickness = 8 messagesContainer.ScrollBarImageColor3 = Color3.fromRGB(200, 0, 0) messagesContainer.CanvasSize = UDim2.new(0, 0, 0, 0) messagesContainer.AutomaticCanvasSize = Enum.AutomaticSize.Y messagesContainer.Parent = container
local messagesLayout = Instance.new("UIListLayout")
messagesLayout.Padding = UDim.new(0, 15) messagesLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center messagesLayout.SortOrder = Enum.SortOrder.LayoutOrder messagesLayout.Parent = messagesContainer
messagesContainer.AutomaticCanvasSize = Enum.AutomaticSize.None
local function refreshCanvas() messagesContainer.CanvasSize = UDim2.new(0, 0, 0, messagesLayout.AbsoluteContentSize.Y + 20) end
messagesLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(refreshCanvas)
local messages = {
    {text = "🇺🇸 SCRIPT UNDER MAINTENANCE FOR THE NEXT 48 HOURS\nJOIN OUR DISCORD FOR MORE INFORMATION"},
    {text = "🇧🇷 SCRIPT EM MANUTENÇÃO PELAS PRÓXIMAS 48 HORAS\nENTRE NO DISCORD PARA MAIS INFORMAÇÕES"},
    {text = "🇪🇸 SCRIPT EN MANTENIMIENTO DURANTE LAS PRÓXIMAS 48 HORAS\nÚNETE AL DISCORD PARA MÁS INFORMACIÓN"},
    {text = "🇨🇳 脚本将在接下来的48小时内进行维护\n加入我们的Discord获取更多信息"},
    {text = "🇻🇳 KỊCH BẢN ĐANG ĐƯỢC BẢO TRÌ TRONG 48 GIỜ TỚI\nTHAM GIA DISCORD ĐỂ BIẾT THÊM THÔNG TIN"},
    {text = "🇷🇺 СКРИПТ НА ОБСЛУЖИВАНИИ В ТЕЧЕНИЕ 48 ЧАСОВ\nПРИСОЕДИНЯЙТЕСЬ К DISCORD ДЛЯ ИНФОРМАЦИИ"},
    {text = "🇯🇵 スクリプトは48時間メンテナンス中\n詳細はDiscordに参加してください"},
    {text = "🇹🇭 สคริปต์กำลังปิดปรับปรุงเป็นเวลา 48 ชั่วโมงข้างหน้า\nเข้าร่วม Discord ของเราเพื่อข้อมูลเพิ่มเติม"}
}
for i, messageData in ipairs(messages) do
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, -20, 0, 0) row.AutomaticSize = Enum.AutomaticSize.Y row.BackgroundColor3 = Color3.fromRGB(25, 25, 25) row.BorderSizePixel = 0 row.ZIndex = 4 row.Parent = messagesContainer
    local rowCorner = Instance.new("UICorner")
    rowCorner.CornerRadius = UDim.new(0, 12) rowCorner.Parent = row
    local rowStroke = Instance.new("UIStroke")
    rowStroke.Color = Color3.fromRGB(40, 40, 40) rowStroke.Thickness = 1 rowStroke.Parent = row
    local rowPadding = Instance.new("UIPadding")
    rowPadding.PaddingLeft = UDim.new(0, 15) rowPadding.PaddingRight = UDim.new(0, 15) rowPadding.PaddingTop = UDim.new(0, 12) rowPadding.PaddingBottom = UDim.new(0, 12) rowPadding.Parent = row
    local messageLabel = Instance.new("TextLabel")
    messageLabel.Size = UDim2.new(1, 0, 0, 0) messageLabel.AutomaticSize = Enum.AutomaticSize.Y messageLabel.BackgroundTransparency = 1 messageLabel.TextWrapped = true messageLabel.Font = Enum.Font.Gotham messageLabel.TextSize = 16 messageLabel.TextColor3 = Color3.fromRGB(255, 255, 255) messageLabel.Text = messageData.text messageLabel.TextXAlignment = Enum.TextXAlignment.Left messageLabel.ZIndex = 5 messageLabel.Parent = row
end
local discordMainContainer = Instance.new("Frame")
discordMainContainer.Size = UDim2.new(1, -40, 0, 90) discordMainContainer.Position = UDim2.new(0, 20, 1, -100) discordMainContainer.BackgroundTransparency = 1 discordMainContainer.ZIndex = 2 discordMainContainer.Parent = container

local function createPartnerBar(xAnchor, accentColor, logoId, link)
    local discordContainer = Instance.new("Frame")
    discordContainer.Size = UDim2.new(0.48, 0, 0, 80) discordContainer.AnchorPoint = Vector2.new(xAnchor, 0.5) discordContainer.Position = UDim2.new(xAnchor, 0, 0.5, 0) discordContainer.BackgroundColor3 = Color3.fromRGB(20, 20, 20) discordContainer.BorderSizePixel = 0 discordContainer.ZIndex = 4 discordContainer.Parent = discordMainContainer
    local discordCorner = Instance.new("UICorner")
    discordCorner.CornerRadius = UDim.new(0, 15) discordCorner.Parent = discordContainer
    local discordStroke = Instance.new("UIStroke")
    discordStroke.Color = accentColor discordStroke.Thickness = 1 discordStroke.Parent = discordContainer
    local discordLayout = Instance.new("UIListLayout")
    discordLayout.FillDirection = Enum.FillDirection.Horizontal discordLayout.Padding = UDim.new(0, 8) discordLayout.VerticalAlignment = Enum.VerticalAlignment.Center discordLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center discordLayout.Parent = discordContainer
    local discordIcon = Instance.new("ImageLabel")
    discordIcon.Size = UDim2.new(0, 36, 0, 36) discordIcon.BackgroundTransparency = 1 discordIcon.Image = logoId discordIcon.ZIndex = 5 discordIcon.Parent = discordContainer
    local textColumn = Instance.new("Frame")
    textColumn.Size = UDim2.new(0, 160, 0, 60) textColumn.BackgroundTransparency = 1 textColumn.ZIndex = 5 textColumn.Parent = discordContainer
    local textColumnLayout = Instance.new("UIListLayout")
    textColumnLayout.Padding = UDim.new(0, 6) textColumnLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center textColumnLayout.VerticalAlignment = Enum.VerticalAlignment.Center textColumnLayout.Parent = textColumn
    local discordText = Instance.new("TextLabel")
    discordText.Size = UDim2.new(1, 0, 0, 20) discordText.BackgroundTransparency = 1 discordText.TextScaled = true discordText.Font = Enum.Font.GothamBold discordText.TextColor3 = Color3.fromRGB(200, 200, 255) discordText.Text = link discordText.ZIndex = 5 discordText.Parent = textColumn
    local copyButton = Instance.new("TextButton")
    copyButton.Size = UDim2.new(1, 0, 0, 34) copyButton.BackgroundColor3 = accentColor copyButton.BorderSizePixel = 0 copyButton.Text = "📋 COPY" copyButton.TextColor3 = Color3.fromRGB(255, 255, 255) copyButton.TextScaled = true copyButton.Font = Enum.Font.GothamBold copyButton.ZIndex = 5 copyButton.Parent = textColumn
    local copyButtonCorner = Instance.new("UICorner")
    copyButtonCorner.CornerRadius = UDim.new(0, 10) copyButtonCorner.Parent = copyButton
    local originalColor = copyButton.BackgroundColor3
    copyButton.MouseEnter:Connect(function() TweenService:Create(copyButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(math.min(originalColor.R * 255 + 55, 255), math.min(originalColor.G * 255 + 50, 255), math.min(originalColor.B * 255 + 50, 255))}):Play() end)
    copyButton.MouseLeave:Connect(function() TweenService:Create(copyButton, TweenInfo.new(0.2), {BackgroundColor3 = originalColor}):Play() end)
    copyButton.MouseButton1Click:Connect(function()
        if setclipboard then setclipboard(link) end
        local successTween = TweenService:Create(copyButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(0, 200, 0)})
        local scaleTween = TweenService:Create(copyButton, TweenInfo.new(0.1), {Size = UDim2.new(0, 110, 0, 55)})
        local scaleBackTween = TweenService:Create(copyButton, TweenInfo.new(0.1), {Size = UDim2.new(0, 100, 0, 50)})
        copyButton.Text = "✅ COPIED!"
        successTween:Play() scaleTween:Play()
        task.wait(0.1)
        scaleBackTween:Play()
        task.wait(1.5)
        local resetTween = TweenService:Create(copyButton, TweenInfo.new(0.2), {BackgroundColor3 = originalColor})
        copyButton.Text = "📋 COPY"
        resetTween:Play()
    end)
end

createPartnerBar(0, Color3.fromRGB(200, 0, 0), "rbxassetid://6390505386", "https://discord.gg/GvRmheBpnW")
createPartnerBar(1, Color3.fromRGB(255, 200, 0), "rbxassetid://83247386833105", "https://discord.gg/dW9YQSvC9Y")
local BASE_W, BASE_H = 900, 800
local HEADER_H = 100
local LOGO_S = 60
local SNAME_W, SNAME_H = 200, 60
local DISCORD_BAR_H = 110
local function updateForScreenSize()
    local screen = gui.AbsoluteSize
    local scale = math.min((screen.X * 0.95) / BASE_W, (screen.Y * 0.90) / BASE_H)
    scale = math.min(scale, 1)
    local cW = math.floor(BASE_W * scale)
    local cH = math.floor(BASE_H * scale)
    container.Size = UDim2.new(0, cW, 0, cH)
    container.Position = UDim2.new(0.5, -math.floor(cW / 2), 0.5, -math.floor(cH / 2))
    local hH = math.floor(HEADER_H * scale)
    header.Size = UDim2.new(1, 0, 0, hH)
    local logoS = math.floor(LOGO_S * scale)
    logo.Size = UDim2.new(0, logoS, 0, logoS)
    serverName.Size = UDim2.new(0, math.floor(SNAME_W * scale), 0, math.floor(SNAME_H * scale))
    headerDivider.Size = UDim2.new(0, 2, 0, math.floor(50 * scale))
    goldLogo.Size = UDim2.new(0, logoS, 0, logoS)
    goldName.Size = UDim2.new(0, math.floor(SNAME_W * scale), 0, math.floor(SNAME_H * scale))
    local msgTop = hH + math.floor(10 * scale)
    local msgPad = math.floor(20 * scale)
    local discordReserve = math.floor(DISCORD_BAR_H * scale)
    messagesContainer.Position = UDim2.new(0, msgPad, 0, msgTop)
    messagesContainer.Size = UDim2.new(1, -msgPad * 2, 1, -(msgTop + discordReserve))
end
updateForScreenSize()
task.defer(refreshCanvas)
gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(updateForScreenSize)
