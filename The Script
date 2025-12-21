-- services
local ss = game:GetService('ServerStorage') -- get the server storage so we can grab stored piece models later

-- models
local model = script.Parent -- the main chess model this script belongs to
local board = model.Board -- the board model used to find tiles
local blackParts = model.Black -- folder that holds all black pieces
local whiteParts = model.White -- folder that holds all white pieces
local altPieces = ss:WaitForChild('AlternativePieces') -- folder with replacement pieces (like promoted queens)
local KingHighlights = model:WaitForChild('KingHighlights') -- folder that stores highlight effects for kings

-- properties
local pawnsMoved = {} -- remembers which pawns already moved so they can’t move twice again
local pieceMoves = {} -- stores all possible moves for every piece
local piecePart = {} -- remembers which tile each piece is standing on
local TileCache = {} -- remembers which piece is standing on each tile
local MoveVisuals = {} -- keeps track of highlights and click detectors for moves
local Turn = false -- false means white plays, true means black plays
local selectedPiece = nil -- stores which piece the player clicked

-- raycast params
local boardparams = RaycastParams.new() -- creates raycast settings
boardparams.FilterType = Enum.RaycastFilterType.Include -- only hit specific things
boardparams.FilterDescendantsInstances = {board} -- only raycast against the board tiles

-- ===========================
-- tile / piece helpers
-- ===========================

function UpdateTileCache() -- rebuilds the tile-to-piece map
	TileCache = {} -- clears old tile data
	for piece, tile in pairs(piecePart) do -- loop through every piece we know
		if tile then TileCache[tile] = piece end -- link tile to the piece standing on it
	end
end

local function ClearMoveVisuals() -- removes all move highlights and clickers
	for _, v in ipairs(MoveVisuals) do -- go through every visual object
		if v then v:Destroy() end -- delete it if it exists
	end
	MoveVisuals = {} -- reset the visuals list
end

function GetTileUnderPiece(Piece) -- finds which tile is under a piece
	local raycastResult = workspace:Raycast(Piece:GetPivot().Position, -Piece:GetPivot().UpVector * 25, boardparams) -- shoot a ray straight down
	if raycastResult then -- if the ray hits something
		piecePart[Piece] = raycastResult.Instance -- remember this tile belongs to the piece
		TileCache[raycastResult.Instance] = Piece -- remember this piece is on this tile
		return raycastResult.Instance -- give the tile back
	end
end

function IsTileBlocked(Tile, Piece) -- checks if a tile is blocked by a friendly piece
	if not Tile then return false end -- no tile means nothing is blocking
	local occupier = TileCache[Tile] -- check who is standing on this tile
	if occupier then -- if someone is there
		if occupier.Parent == Piece.Parent then return true end -- block if same team
	end
	return false -- otherwise it is not blocked
end

function GetCFrameFromTile(Tile, Piece) -- calculates where the piece should stand on a tile
	local cf, size = Piece:GetBoundingBox() -- get the size of the piece
	local ycalculated = Tile.Size.Y/2 + size.Y/2 -- lift piece so it sits on top of the tile
	return CFrame.new(Tile.Position) * CFrame.new(0, ycalculated, 0) * CFrame.Angles(0, math.rad(Piece.Hitbox.Orientation.Y), 0) -- place and rotate piece correctly
end

-- ===========================
-- move generation
-- ===========================

function GetTilesInLine(StartingTile, Direction, MaxTiles, Piece, Skip) -- walks in a straight line to collect tiles
	local tiles = {} -- list of tiles we can move to
	local currentTile = StartingTile -- start from the current tile
	MaxTiles = MaxTiles or math.huge -- if no max is given, allow infinite distance
	for i = 1, MaxTiles do -- move step by step
		if not currentTile then break end -- stop if there is no tile
		local cframe = CFrame.new(currentTile.Position, currentTile.Position + Direction) * CFrame.new(0,0,-2) + Vector3.new(0, 10, 0) -- aim forward and slightly up
		local raycastResult = workspace:Raycast(cframe.Position, -cframe.UpVector * 50, boardparams) -- raycast down to find next tile
		if not raycastResult then break end -- stop if board ends
		local nextTile = raycastResult.Instance -- store the tile we found
		if IsTileBlocked(nextTile, Piece) and not Skip then break end -- stop if friendly piece blocks
		table.insert(tiles, nextTile) -- add tile as valid move
		local occupier = TileCache[nextTile] -- check if enemy is there
		if occupier and occupier.Parent ~= Piece.Parent and not Skip then break end -- allow capture but stop moving after
		currentTile = nextTile -- move forward to the next tile
	end
	return tiles -- return all collected tiles
end

function GetPawnForwardTiles(Piece) -- figures out how a pawn moves forward
	local tiles = {} -- stores forward moves
	local startTile = piecePart[Piece] or GetTileUnderPiece(Piece) -- find pawn’s tile
	if not startTile then return tiles end -- stop if no tile
	local forward = Piece.PrimaryPart.CFrame.LookVector -- direction pawn is facing
	local maxSteps = pawnsMoved[Piece] and 1 or 2 -- two steps only if pawn never moved
	for step = 1, maxSteps do -- move one step at a time
		local nextTile = GetTilesInLine(startTile, forward, step, Piece)[step] -- get tile in front
		if not nextTile or TileCache[nextTile] then break end -- stop if blocked
		table.insert(tiles, nextTile) -- add tile as valid move
	end
	return tiles -- return forward tiles
end

function GetPawnAttackTiles(Piece) -- figures out which tiles a pawn can attack
	local tiles = {} -- stores attack tiles
	local startTile = piecePart[Piece] or GetTileUnderPiece(Piece) -- find pawn’s tile
	if not startTile then return tiles end -- stop if missing
	local cf = Piece.PrimaryPart.CFrame -- get pawn direction
	for _, dir in ipairs({(cf.LookVector + cf.RightVector)*5, (cf.LookVector - cf.RightVector)*5}) do -- check both diagonals
		local nextTile = GetTilesInLine(startTile, dir, 1, Piece)[1] -- look one tile diagonally
		if nextTile and TileCache[nextTile] and TileCache[nextTile].Parent ~= Piece.Parent then -- enemy only
			table.insert(tiles, nextTile) -- add capture tile
		end
	end
	return tiles -- return attack tiles
end

function GetKnightMoves(StartingTile, Knight) -- calculates knight l-shaped moves
	local KnightCFrame = Knight.PrimaryPart.CFrame -- knight direction
	local tiles = {} -- stores knight moves
	local forward = KnightCFrame.LookVector -- forward direction
	local right = KnightCFrame.RightVector -- side direction
	local longDirs = {forward,-forward, right, -right} -- directions for long step
	for _, longDir in longDirs do -- try each long direction
		local step2 = GetTilesInLine(StartingTile, longDir, 1, Knight, true)[1] -- move one tile first
		if not step2 then continue end -- skip if invalid
		local newCFR = CFrame.new(step2.Position, step2.Position + longDir) -- rotate from new tile
		local diagonalDirs = {newCFR.LookVector + newCFR.RightVector, newCFR.LookVector - newCFR.RightVector} -- sideways step
		for _, dir in ipairs(diagonalDirs) do -- try both sideways directions
			local step1 = GetTilesInLine(step2, dir, 1, Knight)[1] -- final knight landing tile
			if step1 then table.insert(tiles, step1) end -- add valid move
		end
	end
	return tiles -- return knight moves
end

function GetAllTiles(Piece) -- gets all possible moves for a piece
	local startTile = piecePart[Piece] or GetTileUnderPiece(Piece) -- find piece tile
	if not startTile then return {} end -- stop if missing
	local tiles = {} -- stores moves
	local cf = Piece.PrimaryPart.CFrame -- piece direction

	local function AppendTiles(list) -- helper to safely add tiles
		for _, tile in ipairs(list) do -- go through tiles
			if IsTileBlocked(tile, Piece) then break end -- stop if friendly piece blocks
			table.insert(tiles, tile) -- add move
		end
	end

	if Piece.Name == "Pawn" then -- pawn logic
		AppendTiles(GetPawnForwardTiles(Piece)) -- forward moves
		AppendTiles(GetPawnAttackTiles(Piece)) -- attack moves
	elseif Piece.Name == "Bishop" then -- bishop logic
		for _, dir in ipairs({cf.LookVector + cf.RightVector, cf.LookVector - cf.RightVector}) do
			AppendTiles(GetTilesInLine(startTile, dir, nil, Piece))
			AppendTiles(GetTilesInLine(startTile, -dir, nil, Piece))
		end
	elseif Piece.Name == "Rook" then -- rook logic
		for _, dir in ipairs({cf.LookVector, cf.RightVector}) do
			AppendTiles(GetTilesInLine(startTile, dir, nil, Piece))
			AppendTiles(GetTilesInLine(startTile, -dir, nil, Piece))
		end
	elseif Piece.Name == "Queen" then -- queen logic
		for _, dir in ipairs({cf.LookVector, cf.RightVector, cf.LookVector + cf.RightVector, cf.LookVector - cf.RightVector}) do
			AppendTiles(GetTilesInLine(startTile, dir, nil, Piece))
			AppendTiles(GetTilesInLine(startTile, -dir, nil, Piece))
		end
	elseif Piece.Name == "King" then -- king logic
		for _, dir in ipairs({cf.LookVector, cf.RightVector, cf.LookVector + cf.RightVector, cf.LookVector - cf.RightVector}) do
			AppendTiles(GetTilesInLine(startTile, dir, 1, Piece))
			AppendTiles(GetTilesInLine(startTile, -dir, 1, Piece))
		end
	elseif Piece.Name == "Knight" then -- knight logic
		return GetKnightMoves(startTile, Piece)
	end
	return tiles -- return final move list
end

-- ===========================
-- king / danger
-- ===========================

function IsKingInDanger(simTile) -- checks if the current king is being attacked
	local parent = Turn and blackParts or whiteParts -- choose whose turn it is
	local king = parent.King -- get that team’s king
	local kingTile = simTile or piecePart[king] -- use simulated tile or real king tile
	if not kingTile then return false end -- if king tile missing, assume safe

	for piece, _ in pairs(piecePart) do -- loop through every piece on the board
		if piece.Parent == parent then continue end -- skip friendly pieces
		local moves = piece.Name == "Pawn" and GetPawnAttackTiles(piece) or GetAllTiles(piece) -- pawns attack differently
		for _, tile in ipairs(moves) do -- check every tile that enemy piece can attack
			if tile == kingTile then print('still in danger') return true end -- king can be captured
		end
	end

	return false -- no enemy can attack the king
end

function UpdateKingHighlight() -- shows color on king tile based on danger state
	local parent = Turn and blackParts or whiteParts -- choose active team
	local king = parent.King -- get active king
	KingHighlights:ClearAllChildren() -- remove old highlights

	local highlight = Instance.new("Highlight") -- create a new highlight
	highlight.Adornee = GetTileUnderPiece(king) -- attach highlight to king tile
	highlight.DepthMode = Enum.HighlightDepthMode.Occluded -- hide highlight through walls

	local checkmate, stalemate = Checkmate() -- ask game state if match is over

	if checkmate and not stalemate then -- king is fully trapped
		highlight.FillColor = Color3.fromRGB(255, 255, 0) -- yellow means checkmate
		highlight.OutlineColor = Color3.fromRGB(200, 200, 0)
	elseif IsKingInDanger() then -- king can be captured
		highlight.FillColor = Color3.fromRGB(255, 0, 0) -- red means danger
		highlight.OutlineColor = Color3.fromRGB(150, 0, 0)
	elseif stalemate and not checkmate then -- no legal moves but no danger
		highlight.FillColor = Color3.fromRGB(158, 158, 158) -- gray means stalemate
		highlight.OutlineColor = Color3.fromRGB(85, 85, 85)

		local otherHighlight = Instance.new("Highlight") -- highlight the other king too
		otherHighlight.Adornee = GetTileUnderPiece(not Turn and blackParts.King or whiteParts.King)
		otherHighlight.DepthMode = Enum.HighlightDepthMode.Occluded
		otherHighlight.Parent = KingHighlights
		otherHighlight.FillColor = Color3.fromRGB(158, 158, 158)
		otherHighlight.OutlineColor = Color3.fromRGB(85, 85, 85)
	else
		highlight:Destroy() -- remove highlight if nothing special is happening
		return
	end

	highlight.Parent = KingHighlights -- add highlight to folder
end

function FilterDangerousMoves(piece) -- removes moves that would leave king in danger
	local parent = Turn and blackParts or whiteParts -- active team
	local moves = pieceMoves[piece] -- get moves for this piece
	if not moves then return {} end -- no moves means nothing to filter

	local safeMoves = {} -- stores moves that keep king safe

	for _, targetTile in ipairs(moves.CanDo) do -- try every possible move
		local oldTile = piecePart[piece] -- remember original tile
		local capturedPiece -- store captured piece if any

		for other, t in pairs(piecePart) do -- check if this move captures someone
			if t == targetTile and other.Parent ~= parent then capturedPiece = other break end
		end

		piecePart[piece] = targetTile -- pretend the piece moved
		if capturedPiece then piecePart[capturedPiece] = nil end -- pretend enemy is gone

		local kingTile = (piece == parent.King) and targetTile or piecePart[parent.King] -- update king position
		UpdateTileCache() -- rebuild tile map

		if not IsKingInDanger(kingTile) then table.insert(safeMoves, targetTile) end -- keep move if king is safe

		piecePart[piece] = oldTile -- undo fake move
		if capturedPiece then piecePart[capturedPiece] = targetTile end -- restore enemy
		UpdateTileCache() -- rebuild tile map again
	end

	return safeMoves -- return only safe moves
end

function FilterAllMoves() -- filters dangerous moves for all active pieces
	for piece, _ in pairs(pieceMoves) do -- loop through all pieces with moves
		if piece.Parent == (Turn and blackParts or whiteParts) then -- only current team
			pieceMoves[piece].CanDo = FilterDangerousMoves(piece) -- replace moves with safe ones
		end
	end
end

function CanAnyPieceSaveKing() -- checks if any move can stop check
	local parent = Turn and blackParts or whiteParts -- active team
	local king = parent.King -- get king

	for piece, _ in pairs(piecePart) do -- loop through all pieces
		if piece.Parent ~= parent then continue end -- skip enemies

		UpdateAllPieceMoves() -- refresh move lists
		local moves = pieceMoves[piece] -- get moves
		if not moves then continue end

		for _, targetTile in ipairs(moves.CanDo) do -- try every move
			local oldTile = piecePart[piece] -- remember position
			local capturedPiece

			for other, t in pairs(piecePart) do -- check capture
				if t == targetTile and other.Parent ~= parent then capturedPiece = other break end
			end

			piecePart[piece] = targetTile -- fake move
			if capturedPiece then piecePart[capturedPiece] = nil end

			local kingTile = (piece == king) and targetTile or piecePart[king]
			UpdateTileCache()

			local safe = not IsKingInDanger(kingTile) -- check if king survives

			piecePart[piece] = oldTile -- undo move
			if capturedPiece then piecePart[capturedPiece] = targetTile end
			UpdateTileCache()

			if safe then return true end -- found a saving move
		end
	end

	return false -- no move can save the king
end

function GetCountOfMoves() -- counts how many legal moves exist
	local count = 0 -- start at zero
	local parent = Turn and blackParts or whiteParts -- active team

	for piece, moves in pairs(pieceMoves) do -- loop through move tables
		if piece.Parent ~= parent then continue end -- skip enemies
		count += #moves.CanDo -- add number of legal moves
	end

	return count -- return total
end

function Checkmate() -- decides if game is over
	if GetCountOfMoves() == 0 and not IsKingInDanger() then return false, true end -- stalemate
	if GetCountOfMoves() > 0 and not IsKingInDanger() then return false end -- normal play
	if CanAnyPieceSaveKing() then return false end -- king can still be saved
	return true -- checkmate
end

function IsPawnOnLastRank(pawn) -- checks if pawn reached end of board
	local tile = piecePart[pawn] -- get pawn tile
	if not tile then return false end
	local forward = pawn.PrimaryPart.CFrame.LookVector -- pawn direction
	local ray = workspace:Raycast(tile.Position, forward * 25, boardparams) -- check if tile exists ahead
	return ray == nil -- no tile ahead means last rank
end

function TransformPawn(pawn) -- replaces pawn with a queen
	local parent = pawn.Parent -- team folder
	local tile = piecePart[pawn] -- pawn tile
	if not tile then return end

	local newPiece = altPieces:FindFirstChild(parent.Name .. "Queen"):Clone() -- clone queen model
	newPiece.Parent = parent -- put queen on same team
	newPiece.Name = "Queen" -- rename piece
	newPiece:PivotTo(GetCFrameFromTile(tile, newPiece)) -- place queen on tile

	piecePart[pawn] = nil -- remove pawn tracking
	pieceMoves[pawn] = nil
	pawnsMoved[pawn] = nil
	pawn:Destroy() -- delete pawn

	piecePart[newPiece] = tile -- register queen tile

	local detector = newPiece:FindFirstChildWhichIsA("ClickDetector") -- find click detector
	UpdateAllPieceMoves() -- recalc moves

	if detector then -- allow queen to be selected
		detector.MouseClick:Connect(function()
			SelectPiece(newPiece)
		end)
	end

	return newPiece -- return new queen
end

function UpdateAllPieceMoves() -- recalculates all moves
	table.clear(pieceMoves) -- remove old move data
	UpdateTileCache() -- rebuild tile map

	for piece, tile in pairs(piecePart) do -- loop through all pieces
		if not tile then continue end
		pieceMoves[piece] = { CanDo = GetAllTiles(piece) } -- calculate moves
	end
end

function HandleClickers() -- disables clicking enemy pieces
	for _, team in ipairs({blackParts:GetChildren(), whiteParts:GetChildren()}) do -- loop both teams
		for _, piece in ipairs(team) do -- loop pieces
			local detector = piece:FindFirstChildWhichIsA("ClickDetector")
			if detector then
				local parent = Turn and blackParts or whiteParts
				if piece.Parent ~= parent then
					detector.MaxActivationDistance = 0 -- disable enemy click
				else
					detector.MaxActivationDistance = 32 -- enable friendly click
				end
			end
		end
	end
end

function SelectPiece(piece) -- handles clicking a piece
	local parent = Turn and blackParts or whiteParts
	if piece.Parent ~= parent then return end -- ignore wrong team

	ClearMoveVisuals() -- remove old move visuals
	selectedPiece = piece -- remember selected piece

	local legal = FilterDangerousMoves(piece) -- get safe moves

	for _, tile in ipairs(legal) do -- loop through legal tiles
		local isCapture, captured

		for other, t in pairs(piecePart) do -- check if capture
			if t == tile and other.Parent ~= parent then isCapture = true; captured = other break end
		end

		local highlight = Instance.new("Highlight") -- create highlight
		highlight.Adornee = tile
		highlight.DepthMode = Enum.HighlightDepthMode.Occluded

		if isCapture then
			highlight.FillColor = Color3.fromRGB(200, 40, 40) -- red means capture
			highlight.OutlineColor = Color3.fromRGB(120, 0, 0)
		else
			highlight.FillColor = Color3.fromRGB(40, 200, 170) -- green means move
			highlight.OutlineColor = Color3.fromRGB(0, 120, 90)
		end

		highlight.Parent = tile
		table.insert(MoveVisuals, highlight)

		local click = Instance.new("ClickDetector") -- click detector for tile
		click.MaxActivationDistance = 32
		click.Parent = tile
		table.insert(MoveVisuals, click)

		click.MouseClick:Connect(function()
			ClearMoveVisuals()

			if isCapture and captured then
				piecePart[captured] = nil
				captured:Destroy()
			end

			piecePart[piece] = tile
			piece:PivotTo(GetCFrameFromTile(tile, piece))
			pawnsMoved[piece] = true

			if piece.Name == "Pawn" and IsPawnOnLastRank(piece) then TransformPawn(piece) end

			Turn = not Turn
			HandleClickers()
			UpdateKingHighlight()
			UpdateAllPieceMoves()
			FilterAllMoves()
		end)
	end
end

-- ===========================
-- initialize pieces
-- ===========================

for _, team in ipairs({blackParts:GetChildren(), whiteParts:GetChildren()}) do -- loop both teams
	for _, piece in ipairs(team) do -- loop each piece
		GetTileUnderPiece(piece) -- register starting tile
		local detector = piece:FindFirstChildWhichIsA("ClickDetector")
		HandleClickers()
		if detector then
			detector.MouseClick:Connect(function()
				SelectPiece(piece)
			end)
		end
	end
end

UpdateAllPieceMoves() -- calculate initial moves
FilterAllMoves() -- remove illegal starting moves
