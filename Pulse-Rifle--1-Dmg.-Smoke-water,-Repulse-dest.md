
```lua

local mod = modApi:getCurrentMod()
local utils = require(mod.scriptPath .."libs/utils")
local effectBurst = mod.libs.effectBurst
local worldConstants = mod.libs.worldConstants

lmn_ds_PulseRifle = Skill:new{
	Name = "Pulse Rifle",
	Description = "Teleport, and fire a damaging and pushing projectile back in the direction you came from.",
	Icon = "weapons/ds_pulse_rifle.png",
	Class = "Prime",
	PowerCost = 0,
	Range = INT_MAX,
	Damage = 1,
	LeaveSmoke = false,
	CanFireFromSmoke = false,
	CanFireFromWater = false,
	Repulse = false,
	Upgrades = 2,
	UpgradeList = { "+1 Dmg. Smoke+water", "Repulse dest" },
	UpgradeCost = { 2, 2 },
	TipImage = {
		Unit = Point(2,3),
		Mountain = Point(2,2),
		Target = Point(2,0),
		Enemy1 = Point(2,1)
	}
}


lmn_ds_PulseRifle_A = lmn_ds_PulseRifle:new{
	UpgradeDescription = "+1 Damage. Allow firing from smoke or in water.",
	Damage = 2,
	CanFireFromSmoke = true,
	CanFireFromWater = true,
	TipImage = {
		Unit = Point(2,3),
		Mountain = Point(2,2),
		Target = Point(2,0),
		Water = Point(2,0),
		Smoke = Point(2,0),
		Enemy1 = Point(2,1)
	}
}

lmn_ds_PulseRifle_B = lmn_ds_PulseRifle:new{
	UpgradeDescription = "Repulse at destination.",
	Repulse = true
}

lmn_ds_PulseRifle_AB = lmn_ds_PulseRifle:new{
	Damage = 2,
	CanFireFromSmoke = true,
	CanFireFromWater = true,
	Repulse = true
}

function lmn_ds_PulseRifle:GetTargetArea(point)
	local ret = PointList()

	for dir = DIR_START, DIR_END do
		for k = 1, self.Range do
			local curr = point + DIR_VECTORS[dir] * k

			if not Board:IsValid(curr) then
				break
			end

			if
				not Board:IsBlocked(curr, Pawn:GetPathProf())                            and
				(not utils.IsTerrainWaterLogging(curr, Pawn) or self.CanFireFromWater)   and
				not Board:IsItem(curr)                                                   and
				(not Board:IsSmoke(curr) or self.CanFireFromSmoke)
			then
				ret:push_back(curr)
			end
		end
	end

	return ret
end

function lmn_ds_PulseRifle:GetSkillEffect(p1, p2)
	local ret = lmn_ds_Teleport.GetSkillEffect(self, p1, p2, lmn_ds_Teleport)
	local dir = GetDirection(p1 - p2)
	local target = p1

	-- Repulse effect at destination ------

	if self.Repulse then
		ret:AddBounce(p2, -3)  -- UI effect; for bounciness on the tiles
		for i = DIR_START,DIR_END do
			local curr = p2 + DIR_VECTORS[i]
			local spaceDamage = SpaceDamage(curr, 0, i)
			
			spaceDamage.sAnimation = "airpush_"..i
			ret:AddDamage(spaceDamage)
			ret:AddBounce(curr, -2)
		end
		
		local selfDamage = SpaceDamage(p2, 0)
		selfDamage.sAnimation = "ExploRepulse1"
		ret:AddDamage(selfDamage)
	end

	-------------------------------------


	for k = 1, self.Range do
		local curr = p2 + DIR_VECTORS[dir] * k

		if Board:IsValid(curr) then
			target = curr
		else
			break
		end

		if target ~= p1 and Board:IsBlocked(target, PATH_PROJECTILE) then
			break
		end
	end

	local projectile = SpaceDamage(target, self.Damage, dir)
	projectile.sSound = "/props/electric_smoke_damage"
	projectile.sScript = string.format("Board:AddAnimation(%s, 'ds_explo_plasma', NO_DELAY)", target:GetString())

	ret:AddSound("/impact/generic/tractor_beam")
	ret:AddDelay(0.1)

	local laserDuration = 0.05
	for i = 1, 10 do
		if i < 7 and i % 2 == 0 or i >= 7 then
			ret:AddSound("/props/square_lightup")
		end

		worldConstants:setLaserDuration(ret, laserDuration + 0.05)
		ret:AddProjectile(p2, SpaceDamage(target), "effects/ds_laser", NO_DELAY)
		worldConstants:resetLaserDuration(ret)
		ret:AddDelay(laserDuration)
	end

	ret:AddSound("/weapons/burst_beam")

	local velocity = 1.8
	worldConstants:setSpeed(ret, velocity)
	ret:AddProjectile(p2, projectile, "effects/ds_shot_plasma", NO_DELAY)
	worldConstants:resetSpeed(ret)

	return ret
end

```