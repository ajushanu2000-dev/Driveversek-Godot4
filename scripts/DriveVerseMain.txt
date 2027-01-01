extends Node3D

# DriveVerse 4K — Godot 4.3 Mobile Vulkan Open-World Edition
# Preserves full GLB PBR (Albedo, Normal, Roughness, Metallic, AO, Emissive),
# 2048x2048 real-time directional sun shadows, ACES Filmic, HDR Bloom, 2x MSAA.

const VEHICLE_FLEET := [
	{"name": "Lamborghini Aventador", "glb": "res://assets/lamborghini_aventador.glb", "len": 4.78, "w": 2.03, "h": 1.14, "max_spd": 97.2, "accel": 28.0, "is_bus": false},
	{"name": "Audi S5 Cabriolet 2020", "glb": "res://assets/audi_s5_cabriolet_2020.glb", "len": 4.70, "w": 1.85, "h": 1.38, "max_spd": 69.4, "accel": 21.0, "is_bus": false},
	{"name": "2015 Dodge Challenger", "glb": "res://assets/dodge_challenger_lb.glb", "len": 5.02, "w": 1.92, "h": 1.46, "max_spd": 77.8, "accel": 23.0, "is_bus": false},
	{"name": "Nissan Skyline GT-R R34", "glb": "res://assets/nissan_r34_ff.glb", "len": 4.60, "w": 1.78, "h": 1.36, "max_spd": 69.4, "accel": 22.5, "is_bus": false},
	{"name": "Toyota Altezza TRD", "glb": "res://assets/toyota_altezza_trd.glb", "len": 4.40, "w": 1.72, "h": 1.41, "max_spd": 65.3, "accel": 19.5, "is_bus": false},
	{"name": "MG Hector", "glb": "res://assets/mg_hector.glb", "len": 4.70, "w": 1.84, "h": 1.76, "max_spd": 54.2, "accel": 15.0, "is_bus": false},
	{"name": "Maruti Suzuki Ertiga", "glb": "res://assets/suzuki_ertiga_2022.glb", "len": 4.39, "w": 1.74, "h": 1.69, "max_spd": 47.2, "accel": 13.5, "is_bus": false},
	{"name": "Tata Safari 2021", "glb": "res://assets/tata_safari_2021.glb", "len": 4.66, "w": 1.89, "h": 1.79, "max_spd": 48.6, "accel": 14.5, "is_bus": false},
	{"name": "BMW X7", "glb": "res://assets/bmw_x7_2019.glb", "len": 5.18, "w": 2.00, "h": 1.84, "max_spd": 69.4, "accel": 20.0, "is_bus": false},
	{"name": "Range Rover Sport", "glb": "res://assets/range_rover_sport.glb", "len": 4.95, "w": 2.05, "h": 1.82, "max_spd": 69.4, "accel": 20.0, "is_bus": false},
	{"name": "Toyota Alphard 2025", "glb": "res://assets/toyota_alphard_2025.glb", "len": 5.01, "w": 1.85, "h": 1.95, "max_spd": 50.0, "accel": 15.0, "is_bus": false},
	{"name": "Toyota Innova Zenix 2023", "glb": "res://assets/toyota_innova_zenix_2023.glb", "len": 4.76, "w": 1.85, "h": 1.79, "max_spd": 50.0, "accel": 14.5, "is_bus": false},
	{"name": "Toyota Hilux 2022", "glb": "res://assets/toyota_hilux_2022.glb", "len": 5.33, "w": 1.86, "h": 1.82, "max_spd": 50.0, "accel": 14.0, "is_bus": false},
	{"name": "Toyota Tacoma 2024", "glb": "res://assets/toyota_tacoma_2024.glb", "len": 5.41, "w": 1.98, "h": 1.88, "max_spd": 51.4, "accel": 16.0, "is_bus": false},
	{"name": "Ford Mondeo City Taxi", "glb": "res://assets/city_taxi.glb", "len": 4.87, "w": 1.85, "h": 1.48, "max_spd": 58.3, "accel": 15.5, "is_bus": false},
	{"name": "Chevrolet Malibu Taxi", "glb": "res://assets/malibu_taxi.glb", "len": 4.93, "w": 1.85, "h": 1.46, "max_spd": 58.3, "accel": 15.5, "is_bus": false},
	{"name": "Indian Auto-Rickshaw", "glb": "res://assets/autorikshaw_indian_tuktuk.glb", "len": 2.635, "w": 1.30, "h": 1.71, "max_spd": 22.0, "accel": 10.0, "is_bus": false},
	{"name": "Laksana SR2 Coach Bus", "glb": "res://assets/laksana_sr2_bus.glb", "len": 12.00, "w": 2.55, "h": 3.70, "max_spd": 34.0, "accel": 9.5, "is_bus": true},
	{"name": "Tata Tiago", "glb": "res://assets/tata_tiago.glb", "len": 3.77, "w": 1.68, "h": 1.54, "max_spd": 41.7, "accel": 12.5, "is_bus": false},
	{"name": "Maruti Suzuki Swift", "glb": "res://assets/suzuki_swift_2022.glb", "len": 3.85, "w": 1.73, "h": 1.53, "max_spd": 45.8, "accel": 14.0, "is_bus": false},
	{"name": "Nissan March 12SR", "glb": "res://assets/nissan_march_12sr.glb", "len": 3.72, "w": 1.66, "h": 1.52, "max_spd": 48.6, "accel": 14.5, "is_bus": false},
	{"name": "Toyota Corolla 2017", "glb": "res://assets/toyota_corolla_2017.glb", "len": 4.62, "w": 1.77, "h": 1.47, "max_spd": 54.2, "accel": 15.0, "is_bus": false},
	{"name": "Nissan GT-R Patrol 2013", "glb": "res://assets/nissan_gtr_patrol_2013.glb", "len": 4.69, "w": 1.89, "h": 1.42, "max_spd": 87.5, "accel": 27.0, "is_bus": false},
	{"name": "Lexus LFA Patrol", "glb": "res://assets/lexus_lfa_2012_patrol.glb", "len": 4.50, "w": 1.90, "h": 1.24, "max_spd": 90.3, "accel": 26.5, "is_bus": false},
	{"name": "Ford Shelby GT500 Patrol", "glb": "res://assets/ford_shelby_gt500_patrol.glb", "len": 4.81, "w": 1.94, "h": 1.40, "max_spd": 80.6, "accel": 25.0, "is_bus": false},
	{"name": "City Ambulance 108", "glb": "res://assets/ambulance_shvan92.glb", "len": 5.05, "w": 1.88, "h": 2.45, "max_spd": 42.0, "accel": 12.0, "is_bus": false},
	{"name": "Bugatti EB110 Super Sport 1992", "glb": "res://assets/bugatti_eb110_ss.glb", "len": 4.40, "w": 1.94, "h": 1.13, "max_spd": 98.0, "accel": 29.0, "is_bus": false},
	{"name": "Porsche 911 (Interior)", "glb": "res://assets/porsche_911_interior.glb", "len": 4.52, "w": 1.85, "h": 1.30, "max_spd": 87.0, "accel": 25.5, "is_bus": false},
	{"name": "2025 Kuhl Racing A90 GR Supra", "glb": "res://assets/kuhl_gr_supra_2025.glb", "len": 4.38, "w": 1.86, "h": 1.29, "max_spd": 82.0, "accel": 24.5, "is_bus": false},
	{"name": "2027 Nissan Skyline V38", "glb": "res://assets/nissan_skyline_v38_2027.glb", "len": 4.81, "w": 1.82, "h": 1.44, "max_spd": 84.0, "accel": 25.0, "is_bus": false},
	{"name": "Toyota Mark II JZX81", "glb": "res://assets/toyota_mark_ii_jzx81.glb", "len": 4.69, "w": 1.70, "h": 1.38, "max_spd": 68.0, "accel": 20.5, "is_bus": false},
	{"name": "Maruti Suzuki Alto 800 (2020)", "glb": "res://assets/alto_800_2020.glb", "len": 3.45, "w": 1.52, "h": 1.48, "max_spd": 39.0, "accel": 11.5, "is_bus": false},
	{"name": "Maruti 800 AC", "glb": "res://assets/maruti_800_ac.glb", "len": 3.34, "w": 1.44, "h": 1.41, "max_spd": 36.0, "accel": 10.5, "is_bus": false},
	{"name": "Bugatti Chiron Super Sport 300+", "glb": "res://assets/bugatti_chiron_ss_300.glb", "len": 4.79, "w": 2.04, "h": 1.21, "max_spd": 115.0, "accel": 32.0, "is_bus": false}
]

var sun_light: DirectionalLight3D
var world_env: WorldEnvironment
var sky_mat: ProceduralSkyMaterial
var camera: Camera3D

const DAY_NAMES := ["MON", "TUE", "WED", "THU", "FRI", "SAT", "SUN"]
var current_day: int = 1
var time_of_day_hours: float = 16.4
var day_banner_timer: float = 0.0
var in_vehicle: bool = true
var active_vehicle_idx: int = 0
var camera_mode: int = 0 # 0=Chase, 1=Cockpit, 2=Orbit, 3=BusPassengerSeat
var cam_yaw_offset: float = 0.0
var cam_pitch: float = 0.22

var player_body: CharacterBody3D
var player_visual: Node3D
var vehicles: Array[Dictionary] = []
var glb_cache: Dictionary = {}

# Touch & input state
var joy_vec: Vector2 = Vector2.ZERO
var joy_touch_id: int = -1
var look_touch_id: int = -1
var last_look_pos: Vector2 = Vector2.ZERO
var gas_pressed: bool = false
var brake_pressed: bool = false
var steer_left_pressed: bool = false
var steer_right_pressed: bool = false

# HUD labels
var hud_layer: CanvasLayer
var lbl_stats: Label
var lbl_speed: Label
var lbl_clock: Label
var lbl_car: Label
var joy_base: Control
var joy_knob: Control
var drive_controls: Control
var foot_controls: Control
var settings_panel: PanelContainer
var lbl_settings_title: Label
var quality_preset: String = "HIGH"
var quality_buttons: Dictionary = {}
var impostors_enabled: bool = true
var occlusion_enabled: bool = true
var btn_impostors: Button
var btn_occlusion: Button
var tower_records: Array = [] # { "node": Node3D, "pos": Vector3, "w": float, "h": float, "style": int, "is_impostor": bool }
var impostor_mmi: MultiMeshInstance3D
var impostor_mm: MultiMesh
var impostor_atlas_tex: ImageTexture
var pvs_occluders: Array = [] # Array of Rect2 (min_x, min_z, size_x, size_z)

# AAA Crash Physics, Localized Deformation & Pooled FX
const MAX_DEBRIS := 28
const MAX_SKIDMARKS := 36
var debris_pool: Array = [] # { "node": MeshInstance3D, "vel": Vector3, "rot_vel": Vector3, "life": float, "active": bool }
var skid_pool: Array = [] # Array of MeshInstance3D
var skid_cursor: int = 0
var cam_shake_amp: float = 0.0
var crash_audio_player: AudioStreamPlayer
var crash_audio_pb: AudioStreamGeneratorPlayback
var lbl_damage: Label

var _grounded_forest_cache: Dictionary = {}

func _ready() -> void:
	print("[DV-BOOT] start")
	_setup_environment()
	_setup_camera()
	_setup_mobile_hud()
	print("[DV-BOOT] env/cam/hud ok")
	_build_open_world()
	print("[DV-BOOT] world ok")
	_spawn_vehicles()
	print("[DV-BOOT] vehicles ok (active 3D loaded, others lazy)")
	_spawn_player()
	_update_control_visibility()
	_load_graphics_quality()
	_setup_crash_fx_pools()
	_setup_crash_audio()
	print("[DV-BOOT] ready complete!")

func _setup_environment() -> void:
	sky_mat = ProceduralSkyMaterial.new()
	sky_mat.sky_top_color = Color(0.18, 0.44, 0.82)
	sky_mat.sky_horizon_color = Color(0.68, 0.82, 0.96)
	sky_mat.ground_bottom_color = Color(0.14, 0.16, 0.18)
	sky_mat.ground_horizon_color = Color(0.55, 0.64, 0.72)
	sky_mat.sun_angle_max = 28.0
	sky_mat.sun_curve = 0.08

	var sky := Sky.new()
	sky.sky_material = sky_mat

	var env := Environment.new()
	env.background_mode = Environment.BG_SKY
	env.sky = sky
	env.ambient_light_source = Environment.AMBIENT_SOURCE_SKY
	env.ambient_light_sky_contribution = 0.85
	env.reflected_light_source = Environment.REFLECTION_SOURCE_SKY
	env.tonemap_mode = Environment.TONE_MAPPER_ACES
	env.tonemap_exposure = 1.05
	env.glow_enabled = true
	env.glow_intensity = 0.55
	env.glow_bloom = 0.22
	env.glow_hdr_threshold = 1.1
	env.fog_enabled = true
	env.fog_mode = Environment.FOG_MODE_DEPTH
	env.fog_depth_begin = 150.0
	env.fog_depth_end = 520.0
	env.fog_aerial_perspective = 0.6
	env.adjustment_enabled = true
	env.adjustment_contrast = 1.08
	env.adjustment_saturation = 1.12

	world_env = WorldEnvironment.new()
	world_env.environment = env
	add_child(world_env)

	sun_light = DirectionalLight3D.new()
	sun_light.light_energy = 1.65
	sun_light.shadow_enabled = true
	sun_light.shadow_bias = 0.025
	sun_light.shadow_normal_bias = 0.8
	sun_light.directional_shadow_mode = DirectionalLight3D.SHADOW_PARALLEL_4_SPLITS
	sun_light.directional_shadow_max_distance = 135.0
	sun_light.directional_shadow_blend_splits = true
	add_child(sun_light)

func _load_glb_normalized(path: String, target_size: Vector3, fit_mode: String = "z") -> Node3D:
	if not ResourceLoader.exists(path):
		var stem := path.get_file().get_basename()
		var candidate := "res://assets/" + stem + "/scene.gltf"
		if ResourceLoader.exists(candidate):
			path = candidate
		else:
			var found_path := ""
			var folder := "res://assets/" + stem
			var dir := DirAccess.open(folder)
			if dir != null:
				dir.list_dir_begin()
				var entry := dir.get_next()
				while entry != "" and found_path == "":
					if not entry.begins_with("."):
						var full := folder + "/" + entry
						if dir.current_is_dir():
							var sub := DirAccess.open(full)
							if sub != null:
								sub.list_dir_begin()
								var s_entry := sub.get_next()
								while s_entry != "" and found_path == "":
									if not s_entry.begins_with(".") and not sub.current_is_dir():
										if s_entry.ends_with(".gltf") or s_entry.ends_with(".glb"):
											found_path = full + "/" + s_entry
									s_entry = sub.get_next()
								sub.list_dir_end()
						elif entry.ends_with(".gltf") or entry.ends_with(".glb"):
							found_path = full
					entry = dir.get_next()
				dir.list_dir_end()
			if found_path != "" and ResourceLoader.exists(found_path):
				path = found_path
			else:
				path = "res://assets/lamborghini_aventador.glb"
	if not ResourceLoader.exists(path):
		return null
	var packed: PackedScene = glb_cache.get(path, null)
	if packed == null:
		packed = ResourceLoader.load(path) as PackedScene
		if packed == null:
			return null
		glb_cache[path] = packed
	var inst := packed.instantiate() as Node3D
	if inst == null:
		return null
	var holder := Node3D.new()
	holder.add_child(inst)
	var aabb := _compute_mesh_aabb(holder)
	if aabb.size.length() > 0.001:
		var scale_f: float = target_size.z / maxf(0.01, aabb.size.z)
		if fit_mode == "contain":
			var sx: float = target_size.x / maxf(0.01, aabb.size.x)
			var sy: float = target_size.y / maxf(0.01, aabb.size.y)
			var sz: float = target_size.z / maxf(0.01, aabb.size.z)
			scale_f = minf(sx, minf(sy, sz))
		elif fit_mode == "y" or target_size.z <= 0.01:
			scale_f = target_size.y / maxf(0.01, aabb.size.y)
		else:
			# Prevent ultra-thin Z assets from exploding vertically
			if target_size.y > 0.01 and aabb.size.y * scale_f > target_size.y * 2.2:
				scale_f = target_size.y / maxf(0.01, aabb.size.y)
		holder.scale = Vector3.ONE * scale_f
		var center := aabb.get_center() * scale_f
		var min_y := aabb.position.y * scale_f
		holder.position = Vector3(-center.x, -min_y, -center.z)
	return holder

func _upgrade_vehicle_materials(root: Node) -> void:
	if root is MeshInstance3D:
		var mi := root as MeshInstance3D
		mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_ON
		if mi.mesh != null:
			var sc := mi.mesh.get_surface_count()
			for s in range(sc):
				var orig := mi.get_active_material(s)
				if orig is BaseMaterial3D:
					var mat := orig.duplicate() as BaseMaterial3D
					mat.texture_filter = BaseMaterial3D.TEXTURE_FILTER_LINEAR_WITH_MIPMAPS_ANISOTROPIC
					var tag := (mi.name + " " + mat.resource_name).to_lower()
					if mat.normal_enabled:
						mat.normal_scale = maxf(mat.normal_scale, 1.15)
					if "glass" in tag or "window" in tag or "windshield" in tag:
						mat.roughness = 0.04
						mat.metallic = 0.15
						mat.clearcoat_enabled = true
						mat.clearcoat = 1.0
						mat.clearcoat_roughness = 0.03
					elif "tire" in tag or "tyre" in tag or "rubber" in tag:
						mat.roughness = 0.78
						mat.metallic = 0.0
						mat.clearcoat_enabled = false
					elif "rim" in tag or "wheel" in tag or "chrome" in tag or "caliper" in tag or "calliper" in tag or "brake" in tag or "exhaust" in tag or "badge" in tag or "grille" in tag or "metal" in tag:
						mat.metallic = maxf(mat.metallic, 0.85)
						mat.roughness = minf(mat.roughness, 0.22)
						mat.clearcoat_enabled = true
						mat.clearcoat = 0.65
						mat.clearcoat_roughness = 0.10
					elif "light" in tag or "lamp" in tag or "emissive" in tag:
						mat.roughness = 0.08
						mat.clearcoat_enabled = true
						mat.clearcoat = 0.9
						if mat.emission_enabled:
							mat.emission_energy_multiplier = maxf(mat.emission_energy_multiplier, 1.8)
					elif "interior" in tag or "seat" in tag or "dash" in tag or "carpet" in tag or "cabin" in tag or "leather" in tag:
						mat.roughness = clampf(mat.roughness, 0.45, 0.82)
						mat.clearcoat_enabled = false
					else:
						mat.metallic = maxf(mat.metallic, 0.35)
						mat.roughness = minf(mat.roughness, 0.24)
						mat.clearcoat_enabled = true
						mat.clearcoat = 0.92
						mat.clearcoat_roughness = 0.06
						mat.rim_enabled = true
						mat.rim = 0.25
						mat.rim_tint = 0.4
					mi.set_surface_override_material(s, mat)
	for child in root.get_children():
		_upgrade_vehicle_materials(child)

func _compute_mesh_aabb(node: Node, parent_xform: Transform3D = Transform3D.IDENTITY, include_self: bool = false) -> AABB:
	var combined := AABB()
	var has_any := false
	var cur_xform := parent_xform
	if include_self and node is Node3D:
		cur_xform = parent_xform * (node as Node3D).transform
	if include_self and node is MeshInstance3D and (node as MeshInstance3D).mesh != null:
		combined = cur_xform * (node as MeshInstance3D).mesh.get_aabb()
		has_any = true
	for child in node.get_children():
		var sub := _compute_mesh_aabb(child, cur_xform, true)
		if sub.size.length() > 0.0001:
			combined = sub if not has_any else combined.merge(sub)
			has_any = true
	return combined

func _flatten_grass_or_terrain_mesh(mi: MeshInstance3D, node_xform: Transform3D, target_y: float) -> void:
	# Flattens any elevated hill/terrain/grass slab mesh so its grass sits flush at ground level
	if mi.mesh == null or not (mi.mesh is ArrayMesh):
		return
	var cache_key := "%d_%.2f" % [mi.mesh.get_instance_id(), target_y]
	if _grounded_forest_cache.has(cache_key):
		mi.mesh = _grounded_forest_cache[cache_key]
		return
	var src_mesh := mi.mesh as ArrayMesh
	var inv_xform := node_xform.affine_inverse()
	var new_mesh := ArrayMesh.new()
	var surf_count := src_mesh.get_surface_count()
	var modified := false
	for s in range(surf_count):
		var arrays := src_mesh.surface_get_arrays(s)
		if arrays.is_empty():
			continue
		var verts: PackedVector3Array = arrays[Mesh.ARRAY_VERTEX]
		if verts.is_empty():
			continue
		var min_wy := 1e9
		var max_wy := -1e9
		for i in range(verts.size()):
			var wy := (node_xform * verts[i]).y
			if wy < min_wy:
				min_wy = wy
			if wy > max_wy:
				max_wy = wy
		var span_y := maxf(0.001, max_wy - min_wy)
		if span_y > 0.25 or min_wy > target_y + 0.12 or min_wy < target_y - 0.15:
			modified = true
			var new_verts := PackedVector3Array()
			new_verts.resize(verts.size())
			for i in range(verts.size()):
				var wp := node_xform * verts[i]
				# Compress vertical elevation into a flat ground-hugging grass layer [target_y + 0.01 .. target_y + 0.08]
				var t := clampf((wp.y - min_wy) / span_y, 0.0, 1.0)
				wp.y = target_y + 0.01 + t * 0.07
				new_verts[i] = inv_xform * wp
			arrays[Mesh.ARRAY_VERTEX] = new_verts
		var prim := src_mesh.surface_get_primitive_type(s)
		new_mesh.add_surface_from_arrays(prim, arrays)
		var mat := src_mesh.surface_get_material(s)
		if mat != null:
			new_mesh.surface_set_material(new_mesh.get_surface_count() - 1, mat)
	if modified:
		_grounded_forest_cache[cache_key] = new_mesh
		mi.mesh = new_mesh

func _ground_forest_to_level(holder: Node3D, target_y: float = 0.0, flatten_terrain: bool = true) -> void:
	# Ensures every tree, bush, grass clump, and forest terrain inside a loaded GLB sits flush at ground level (no floating grass or elevated hills)
	if holder == null:
		return
	# Descend past single-child wrapper nodes (Sketchfab_model -> root -> Scene) to find the object group
	var group_node: Node = holder
	var group_xform: Transform3D = holder.transform
	for _depth in range(8):
		var node3d_children: Array[Node3D] = []
		for ch in group_node.get_children():
			if ch is Node3D:
				node3d_children.append(ch as Node3D)
		if node3d_children.size() == 1 and not (node3d_children[0] is MeshInstance3D):
			group_node = node3d_children[0]
			group_xform = group_xform * (group_node as Node3D).transform
		else:
			break

	var total_aabb := _compute_mesh_aabb(holder, holder.transform, true)
	var total_span := maxf(0.1, maxf(total_aabb.size.x, total_aabb.size.z))
	if absf(group_xform.basis.determinant()) < 1e-8:
		return
	var inv_group_basis: Basis = group_xform.basis.inverse()

	for ch in group_node.get_children():
		if not (ch is Node3D):
			continue
		var obj := ch as Node3D
		var obj_aabb := _compute_mesh_aabb(obj, group_xform, true)
		if obj_aabb.size.length() < 0.0001:
			continue
		var nm := obj.name.to_lower()
		# Skip standalone tree canopies/leaves so they stay attached to their trunks
		if nm.contains("leaf") or nm.contains("leaves") or nm.contains("canopy") or nm.contains("crown") or nm.contains("needle"):
			continue
		var is_terrain_name := nm.contains("terrain") or nm.contains("ground") or nm.contains("hill") or nm.contains("landscape") or nm.contains("floor") or nm.contains("plane") or nm.contains("soil") or nm.contains("meadow") or nm.contains("field")
		var is_wide_ground := maxf(obj_aabb.size.x, obj_aabb.size.z) > total_span * 0.55 and obj_aabb.size.y < maxf(obj_aabb.size.x, obj_aabb.size.z) * 0.65
		if flatten_terrain and (is_terrain_name or is_wide_ground):
			# Flatten elevated hill/ground slabs so grass lies flat on the real ground level
			var stack: Array = [[obj, group_xform * obj.transform]]
			while not stack.is_empty():
				var pair: Array = stack.pop_back()
				var cur_n: Node = pair[0]
				var cur_xf: Transform3D = pair[1]
				if cur_n is MeshInstance3D:
					_flatten_grass_or_terrain_mesh(cur_n as MeshInstance3D, cur_xf, target_y)
				for sub_c in cur_n.get_children():
					if sub_c is Node3D:
						stack.append([sub_c, cur_xf * (sub_c as Node3D).transform])
		else:
			# Snap every tree, bush, grass clump, and rock firmly onto target_y (embedded 5cm to prevent any air gap)
			var embed := 0.02 if (nm.contains("grass") or nm.contains("flower") or nm.contains("fern") or nm.contains("bush")) else 0.06
			var dy := (target_y - embed) - obj_aabb.position.y
			if absf(dy) > 0.02:
				obj.position += inv_group_basis * Vector3(0.0, dy, 0.0)

	# Final safety pass: ensure the entire holder rests firmly on target_y with zero air gap
	var final_aabb := _compute_mesh_aabb(holder, holder.transform, true)
	if final_aabb.size.length() > 0.001:
		var final_dy := (target_y - 0.04) - final_aabb.position.y
		if absf(final_dy) > 0.02:
			holder.position.y += final_dy

func _make_box(pos: Vector3, sz: Vector3, col: Color, rough: float = 0.78, metal: float = 0.02, solid: bool = true, yaw: float = 0.0) -> Node3D:
	var holder: Node3D = StaticBody3D.new() if solid else Node3D.new()
	holder.position = pos
	holder.rotation.y = yaw
	var mi := MeshInstance3D.new()
	var bm := BoxMesh.new()
	bm.size = sz
	var mat := StandardMaterial3D.new()
	mat.albedo_color = col
	mat.roughness = rough
	mat.metallic = metal
	bm.material = mat
	mi.mesh = bm
	mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_ON
	holder.add_child(mi)
	if solid:
		var cs := CollisionShape3D.new()
		var shape := BoxShape3D.new()
		shape.size = sz
		cs.shape = shape
		holder.add_child(cs)
	add_child(holder)
	return holder

func _make_gable_prism(pos: Vector3, sz: Vector3, col: Color, rough: float = 0.82, yaw: float = 0.0) -> MeshInstance3D:
	var st := SurfaceTool.new()
	st.begin(Mesh.PRIMITIVE_TRIANGLES)
	var hx := sz.x * 0.5
	var hy := sz.y * 0.5
	var hz := sz.z * 0.5
	# East & West triangle gable walls
	var tris := [
		[Vector3(hx, -hy, -hz), Vector3(hx, -hy, hz), Vector3(hx, hy, 0.0)],
		[Vector3(-hx, -hy, hz), Vector3(-hx, -hy, -hz), Vector3(-hx, hy, 0.0)],
		# South slope (+Z)
		[Vector3(-hx, -hy, hz), Vector3(hx, -hy, hz), Vector3(hx, hy, 0.0)],
		[Vector3(-hx, -hy, hz), Vector3(hx, hy, 0.0), Vector3(-hx, hy, 0.0)],
		# North slope (-Z)
		[Vector3(hx, -hy, -hz), Vector3(-hx, -hy, -hz), Vector3(-hx, hy, 0.0)],
		[Vector3(hx, -hy, -hz), Vector3(-hx, hy, 0.0), Vector3(hx, hy, 0.0)]
	]
	for t in tris:
		var n: Vector3 = (t[1] - t[0]).cross(t[2] - t[0]).normalized()
		st.set_normal(n)
		for v in t:
			st.add_vertex(v)
	var mi := MeshInstance3D.new()
	mi.mesh = st.commit()
	var mat := StandardMaterial3D.new()
	mat.albedo_color = col
	mat.roughness = rough
	mi.material_override = mat
	mi.position = pos
	mi.rotation.y = yaw
	mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_ON
	add_child(mi)
	return mi

func _make_mansard_roof(pos: Vector3, base_w: float, base_d: float, lower_h: float, upper_h: float, slate_col: Color, cap_col: Color) -> void:
	# Lower steep blue-gray slate Mansard frustum (4 steeply sloped sides)
	var st := SurfaceTool.new()
	st.begin(Mesh.PRIMITIVE_TRIANGLES)
	var hw0 := base_w * 0.5
	var hd0 := base_d * 0.5
	var inset := 1.25
	var hw1 := maxf(1.0, hw0 - inset)
	var hd1 := maxf(1.0, hd0 - inset)
	var y0 := 0.0
	var y1 := lower_h
	var quads := [
		# +Z front slope
		[Vector3(-hw0, y0, hd0), Vector3(hw0, y0, hd0), Vector3(hw1, y1, hd1), Vector3(-hw1, y1, hd1)],
		# -Z back slope
		[Vector3(hw0, y0, -hd0), Vector3(-hw0, y0, -hd0), Vector3(-hw1, y1, -hd1), Vector3(hw1, y1, -hd1)],
		# +X east slope
		[Vector3(hw0, y0, hd0), Vector3(hw0, y0, -hd0), Vector3(hw1, y1, -hd1), Vector3(hw1, y1, hd1)],
		# -X west slope
		[Vector3(-hw0, y0, -hd0), Vector3(-hw0, y0, hd0), Vector3(-hw1, y1, hd1), Vector3(-hw1, y1, -hd1)]
	]
	for q in quads:
		var n: Vector3 = (q[1] - q[0]).cross(q[2] - q[0]).normalized()
		st.set_normal(n)
		st.add_vertex(q[0])
		st.add_vertex(q[1])
		st.add_vertex(q[2])
		st.set_normal(n)
		st.add_vertex(q[0])
		st.add_vertex(q[2])
		st.add_vertex(q[3])
	var lower_mi := MeshInstance3D.new()
	lower_mi.mesh = st.commit()
	var lower_mat := StandardMaterial3D.new()
	lower_mat.albedo_color = slate_col
	lower_mat.roughness = 0.62
	lower_mat.metallic = 0.08
	lower_mi.material_override = lower_mat
	lower_mi.position = pos
	lower_mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_ON
	add_child(lower_mi)

	# Almost-flat upper Mansard roof cap
	var st2 := SurfaceTool.new()
	st2.begin(Mesh.PRIMITIVE_TRIANGLES)
	var hw2 := maxf(0.5, hw1 - 0.85)
	var hd2 := maxf(0.5, hd1 - 0.85)
	var y2 := y1 + upper_h
	var cap_quads := [
		[Vector3(-hw1, y1, hd1), Vector3(hw1, y1, hd1), Vector3(hw2, y2, hd2), Vector3(-hw2, y2, hd2)],
		[Vector3(hw1, y1, -hd1), Vector3(-hw1, y1, -hd1), Vector3(-hw2, y2, -hd2), Vector3(hw2, y2, -hd2)],
		[Vector3(hw1, y1, hd1), Vector3(hw1, y1, -hd1), Vector3(hw2, y2, -hd2), Vector3(hw2, y2, hd2)],
		[Vector3(-hw1, y1, -hd1), Vector3(-hw1, y1, hd1), Vector3(-hw2, y2, hd2), Vector3(-hw2, y2, -hd2)],
		# Flat top deck
		[Vector3(-hw2, y2, hd2), Vector3(hw2, y2, hd2), Vector3(hw2, y2, -hd2), Vector3(-hw2, y2, -hd2)]
	]
	for q in cap_quads:
		var n2: Vector3 = (q[1] - q[0]).cross(q[2] - q[0]).normalized()
		st2.set_normal(n2)
		st2.add_vertex(q[0])
		st2.add_vertex(q[1])
		st2.add_vertex(q[2])
		st2.set_normal(n2)
		st2.add_vertex(q[0])
		st2.add_vertex(q[2])
		st2.add_vertex(q[3])
	var cap_mi := MeshInstance3D.new()
	cap_mi.mesh = st2.commit()
	var cap_mat := StandardMaterial3D.new()
	cap_mat.albedo_color = cap_col
	cap_mat.roughness = 0.70
	cap_mat.metallic = 0.12
	cap_mi.material_override = cap_mat
	cap_mi.position = pos
	cap_mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_ON
	add_child(cap_mi)

func _build_paris_mansard_block(cx: float, cz: float, block_idx: int) -> void:
	var cream_stone := Color(0.92, 0.88, 0.79)
	var cream_trim := Color(0.96, 0.93, 0.86)
	var slate_blue_gray := Color(0.24, 0.29, 0.36)
	var slate_cap := Color(0.30, 0.35, 0.42)
	var iron_black := Color(0.08, 0.09, 0.11)
	var glass_dark := Color(0.11, 0.16, 0.22)
	var shop_glow := Color(0.92, 0.80, 0.56)
	var awning_colors := [
		Color(0.48, 0.12, 0.16), # Parisian burgundy
		Color(0.12, 0.30, 0.22), # Forest green
		Color(0.14, 0.20, 0.36), # Deep navy
		Color(0.56, 0.42, 0.24)  # Warm bronze-tan
	]

	var bw := 26.0
	var bd := 46.0
	var wall_h := 16.0 + float(block_idx % 2) * 2.4
	var lower_roof_h := 3.6
	var upper_roof_h := 0.55

	# 1. Main pale cream Haussmann limestone body (solid collision)
	_make_box(Vector3(cx, wall_h * 0.5, cz), Vector3(bw, wall_h, bd), cream_stone, 0.78, 0.0, true)
	pvs_occluders.append(Rect2(cx - bw * 0.45, cz - bd * 0.45, bw * 0.90, bd * 0.90))

	# Horizontal stone cornices (above ground shops & below Mansard eaves)
	_make_box(Vector3(cx, 3.85, cz), Vector3(bw + 0.55, 0.45, bd + 0.55), cream_trim, 0.74, 0.0, false)
	_make_box(Vector3(cx, wall_h - 0.15, cz), Vector3(bw + 0.85, 0.55, bd + 0.85), cream_trim, 0.74, 0.0, false)

	# 2. Street-level Parisian shops on East & West facades (recessed warm glass + awnings)
	var shop_count := 5
	var shop_step := (bd - 6.0) / float(shop_count)
	for side in [-1.0, 1.0]:
		var fx : float = cx + side * (bw * 0.5 + 0.08)
		for s in range(shop_count):
			var sz_pos := cz - (bd * 0.5 - 3.0) + (float(s) + 0.5) * shop_step
			var awn_col: Color = awning_colors[(block_idx + s) % awning_colors.size()]
			# Shopfront dark frame & warm display window
			_make_box(Vector3(fx, 1.75, sz_pos), Vector3(0.22, 3.1, shop_step - 1.3), iron_black, 0.35, 0.65, false)
			_make_box(Vector3(fx + side * 0.06, 1.65, sz_pos), Vector3(0.16, 2.55, shop_step - 1.9), shop_glow, 0.18, 0.10, false)
			# Classic Parisian shop awning
			_make_box(Vector3(fx + side * 0.55, 3.35, sz_pos), Vector3(1.15, 0.24, shop_step - 1.1), awn_col, 0.82, 0.0, false)

	# 3. Tall French windows + black wrought-iron balconies on upper floors (3 floors above shops)
	var win_bays := 7
	var win_step := (bd - 4.0) / float(win_bays)
	var floor_ys := [6.0, 9.6, 13.2]
	if wall_h > 17.5:
		floor_ys.append(16.0)
	for side in [-1.0, 1.0]:
		var wx : float = cx + side * (bw * 0.5 + 0.07)
		# Continuous Haussmann 2nd-floor & top-floor black iron balconies
		_make_box(Vector3(cx + side * (bw * 0.5 + 0.45), 4.75, cz), Vector3(0.90, 0.14, bd - 1.2), cream_trim, 0.72, 0.0, false)
		_make_box(Vector3(cx + side * (bw * 0.5 + 0.86), 5.30, cz), Vector3(0.08, 0.95, bd - 1.2), iron_black, 0.32, 0.75, false)
		var top_balc_y: float = floor_ys[floor_ys.size() - 1] - 1.25
		_make_box(Vector3(cx + side * (bw * 0.5 + 0.42), top_balc_y, cz), Vector3(0.84, 0.14, bd - 1.2), cream_trim, 0.72, 0.0, false)
		_make_box(Vector3(cx + side * (bw * 0.5 + 0.80), top_balc_y + 0.52, cz), Vector3(0.08, 0.92, bd - 1.2), iron_black, 0.32, 0.75, false)
		for fy in floor_ys:
			for b in range(win_bays):
				var wz := cz - (bd * 0.5 - 2.0) + (float(b) + 0.5) * win_step
				# Tall French window
				_make_box(Vector3(wx, fy, wz), Vector3(0.18, 2.45, 1.45), glass_dark, 0.08, 0.25, false)
				# Window stone header
				_make_box(Vector3(wx + side * 0.06, fy + 1.32, wz), Vector3(0.22, 0.20, 1.72), cream_trim, 0.76, 0.0, false)
				# Individual black iron railing guard
				_make_box(Vector3(wx + side * 0.24, fy - 0.75, wz), Vector3(0.28, 0.82, 1.65), iron_black, 0.32, 0.75, false)

	# 4. Steep blue-gray slate Mansard roof + almost-flat top cap
	_make_mansard_roof(Vector3(cx, wall_h, cz), bw + 0.35, bd + 0.35, lower_roof_h, upper_roof_h, slate_blue_gray, slate_cap)

	# 5. Row of small dormer windows along the steep lower slate roof (East & West sides)
	for side in [-1.0, 1.0]:
		var dx : float = cx + side * (bw * 0.5 - 0.35)
		for b in range(win_bays):
			var dz := cz - (bd * 0.5 - 2.0) + (float(b) + 0.5) * win_step
			_make_box(Vector3(dx, wall_h + 1.55, dz), Vector3(0.95, 1.65, 1.25), cream_trim, 0.75, 0.0, false)
			_make_box(Vector3(dx + side * 0.45, wall_h + 1.50, dz), Vector3(0.14, 1.20, 0.82), glass_dark, 0.10, 0.20, false)
			_make_box(Vector3(dx, wall_h + 2.48, dz), Vector3(1.12, 0.24, 1.45), slate_blue_gray, 0.62, 0.0, false)

	# 6. Tall Parisian chimneys rising from the flat Mansard crown
	var roof_top_y := wall_h + lower_roof_h + upper_roof_h
	for c_i in range(4):
		var ch_z := cz - 15.0 + float(c_i) * 10.0
		var ch_x := cx + (-5.5 if (c_i % 2 == 0) else 5.5)
		_make_box(Vector3(ch_x, roof_top_y + 1.45, ch_z), Vector3(1.05, 3.1, 1.65), cream_stone, 0.84, 0.0, false)
		_make_box(Vector3(ch_x, roof_top_y + 3.12, ch_z), Vector3(1.22, 0.26, 1.82), slate_cap, 0.74, 0.0, false)
		# Terracotta chimney pots
		_make_box(Vector3(ch_x, roof_top_y + 3.45, ch_z - 0.35), Vector3(0.32, 0.52, 0.32), Color(0.68, 0.36, 0.24), 0.86, 0.0, false)
		_make_box(Vector3(ch_x, roof_top_y + 3.45, ch_z + 0.35), Vector3(0.32, 0.52, 0.32), Color(0.68, 0.36, 0.24), 0.86, 0.0, false)
		
func _make_curtain_wall_material(tint_shift: float = 0.0) -> ShaderMaterial:
	var sh := Shader.new()
	sh.code = """
shader_type spatial;
uniform float tint_shift = 0.0;
varying vec3 v_world_pos;
void vertex() {
	v_world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
}
void fragment() {
	// Smooth blue and green glass curtain-wall panels from street to roof
	float floor_h = 3.6;
	float fy = fract(v_world_pos.y / floor_h);
	float floor_id = floor(v_world_pos.y / floor_h);
	float horiz_coord = (v_world_pos.x + v_world_pos.z) * 0.42;
	float fx = fract(horiz_coord);
	float col_id = floor(horiz_coord);

	// Thin crisp white horizontal line at every floor + ultra-fine vertical seam
	bool is_floor_line = (fy < 0.065 || fy > 0.965);
	bool is_mullion = (fx < 0.032);

	float panel_seed = fract(sin(dot(vec2(col_id, floor_id), vec2(12.9898, 78.233))) * 43758.5453);
	vec3 blue_glass = vec3(0.14, 0.42, 0.68);
	vec3 green_glass = vec3(0.12, 0.48, 0.46);
	vec3 panel_col = mix(blue_glass, green_glass, clamp(panel_seed * 0.85 + tint_shift, 0.0, 1.0));
	// Subtle sky & cloud reflection band across the smooth glass skin
	float cloud_band = sin(v_world_pos.y * 0.09 + horiz_coord * 0.35) * 0.5 + 0.5;
	vec3 sky_tint = mix(vec3(0.42, 0.68, 0.94), vec3(0.92, 0.95, 0.98), smoothstep(0.55, 0.95, cloud_band));
	float fres = pow(1.0 - clamp(dot(NORMAL, VIEW), 0.0, 1.0), 3.0);
	vec3 glass_albedo = mix(panel_col, sky_tint, 0.25 + 0.55 * fres);

	if (is_floor_line) {
		ALBEDO = vec3(0.94, 0.96, 0.98);
		ROUGHNESS = 0.22;
		METALLIC = 0.25;
	} else if (is_mullion) {
		ALBEDO = vec3(0.76, 0.82, 0.88);
		ROUGHNESS = 0.25;
		METALLIC = 0.55;
	} else {
		ALBEDO = glass_albedo;
		ROUGHNESS = 0.05;
		METALLIC = 0.82;
		CLEARCOAT = 1.0;
		CLEARCOAT_ROUGHNESS = 0.03;
	}
}
"""
	var smat := ShaderMaterial.new()
	smat.shader = sh
	smat.set_shader_parameter("tint_shift", tint_shift)
	return smat

func _add_glass_tower_mesh(pos: Vector3, mesh: Mesh, mat: Material, col_size: Vector3) -> void:
	var holder := StaticBody3D.new()
	holder.position = pos
	var mi := MeshInstance3D.new()
	mi.mesh = mesh
	mi.material_override = mat
	mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_ON
	holder.add_child(mi)
	var cs := CollisionShape3D.new()
	var sh := BoxShape3D.new()
	sh.size = col_size
	cs.shape = sh
	cs.position.y = col_size.y * 0.5
	holder.add_child(cs)
	add_child(holder)

func _make_twisted_tower_mesh(w: float, d: float, h: float, total_twist_rad: float, steps: int = 24) -> ArrayMesh:
	var st := SurfaceTool.new()
	st.begin(Mesh.PRIMITIVE_TRIANGLES)
	var hw := w * 0.5
	var hd := d * 0.5
	var corners := [Vector2(-hw, -hd), Vector2(hw, -hd), Vector2(hw, hd), Vector2(-hw, hd)]
	for s in range(steps):
		var t0 := float(s) / float(steps)
		var t1 := float(s + 1) / float(steps)
		var y0 := t0 * h
		var y1 := t1 * h
		var a0 := t0 * total_twist_rad
		var a1 := t1 * total_twist_rad
		var sc0 := lerpf(1.0, 0.84, t0)
		var sc1 := lerpf(1.0, 0.84, t1)
		for f in range(4):
			var c0: Vector2 = corners[f]
			var c1: Vector2 = corners[(f + 1) % 4]
			var p00 := Vector3(c0.x * cos(a0) - c0.y * sin(a0), y0, c0.x * sin(a0) + c0.y * cos(a0)) * Vector3(sc0, 1.0, sc0)
			var p10 := Vector3(c1.x * cos(a0) - c1.y * sin(a0), y0, c1.x * sin(a0) + c1.y * cos(a0)) * Vector3(sc0, 1.0, sc0)
			var p11 := Vector3(c1.x * cos(a1) - c1.y * sin(a1), y1, c1.x * sin(a1) + c1.y * cos(a1)) * Vector3(sc1, 1.0, sc1)
			var p01 := Vector3(c0.x * cos(a1) - c0.y * sin(a1), y1, c0.x * sin(a1) + c0.y * cos(a1)) * Vector3(sc1, 1.0, sc1)
			var n := (p10 - p00).cross(p11 - p00).normalized()
			st.set_normal(n)
			st.add_vertex(p00)
			st.add_vertex(p10)
			st.add_vertex(p11)
			st.set_normal(n)
			st.add_vertex(p00)
			st.add_vertex(p11)
			st.add_vertex(p01)
	# Flat roof cap
	var atop := total_twist_rad
	var sct := 0.84
	var top_pts := []
	for f in range(4):
		var c: Vector2 = corners[f]
		top_pts.append(Vector3((c.x * cos(atop) - c.y * sin(atop)) * sct, h, (c.x * sin(atop) + c.y * cos(atop)) * sct))
	st.set_normal(Vector3.UP)
	st.add_vertex(top_pts[0]); st.add_vertex(top_pts[1]); st.add_vertex(top_pts[2])
	st.add_vertex(top_pts[0]); st.add_vertex(top_pts[2]); st.add_vertex(top_pts[3])
	return st.commit()

func _make_slanted_tower_mesh(w: float, d: float, h_low: float, h_high: float) -> ArrayMesh:
	var st := SurfaceTool.new()
	st.begin(Mesh.PRIMITIVE_TRIANGLES)
	var hw := w * 0.5
	var hd := d * 0.5
	var b0 := Vector3(-hw, 0.0, -hd)
	var b1 := Vector3( hw, 0.0, -hd)
	var b2 := Vector3( hw, 0.0,  hd)
	var b3 := Vector3(-hw, 0.0,  hd)
	var t0 := Vector3(-hw, h_low,  -hd)
	var t1 := Vector3( hw, h_high, -hd)
	var t2 := Vector3( hw, h_high,  hd)
	var t3 := Vector3(-hw, h_low,   hd)
	var quads := [
		[b0, b1, t1, t0],
		[b1, b2, t2, t1],
		[b2, b3, t3, t2],
		[b3, b0, t0, t3],
		[t0, t1, t2, t3]
	]
	for q in quads:
		var n: Vector3 = (q[1] - q[0]).cross(q[2] - q[0]).normalized()
		st.set_normal(n)
		st.add_vertex(q[0]); st.add_vertex(q[1]); st.add_vertex(q[2])
		st.set_normal(n)
		st.add_vertex(q[0]); st.add_vertex(q[2]); st.add_vertex(q[3])
	return st.commit()

func _build_right_bank_glass_towers() -> void:
	# Right-bank waterfront embankment across CastleRiver (x > 265)
	_make_box(Vector3(266.0, 0.75, 0.0), Vector3(2.2, 1.6, 360.0), Color(0.56, 0.58, 0.60), 0.84, 0.0, true)
	var mat_blue := _make_curtain_wall_material(-0.15)
	var mat_teal := _make_curtain_wall_material(0.15)
	var mat_cyan := _make_curtain_wall_material(0.0)

	# 1. Rounded Cylindrical Glass Tower (x=288, z=-105, h=68m)
	var cyl := CylinderMesh.new()
	cyl.top_radius = 12.2
	cyl.bottom_radius = 12.8
	cyl.height = 68.0
	cyl.radial_segments = 32
	_add_glass_tower_mesh(Vector3(288.0, 34.0, -105.0), cyl, mat_blue, Vector3(24.0, 68.0, 24.0))

	# 2. Twisted Glass Tower (x=292, z=-42, h=84m, smooth 90-deg twist from street to roof)
	var twist_mesh := _make_twisted_tower_mesh(22.0, 22.0, 84.0, PI * 0.5, 24)
	_add_glass_tower_mesh(Vector3(292.0, 0.0, -42.0), twist_mesh, mat_teal, Vector3(22.0, 84.0, 22.0))

	# 3. Supertall Landmark Glass Tower — much taller than the rest (x=290, z=32, h=142m!)
	var super_base := BoxMesh.new()
	super_base.size = Vector3(26.0, 88.0, 26.0)
	_add_glass_tower_mesh(Vector3(290.0, 44.0, 32.0), super_base, mat_cyan, Vector3(26.0, 142.0, 26.0))
	var super_mid := BoxMesh.new()
	super_mid.size = Vector3(20.0, 38.0, 20.0)
	var mi_mid := MeshInstance3D.new()
	mi_mid.mesh = super_mid
	mi_mid.material_override = mat_blue
	mi_mid.position = Vector3(290.0, 107.0, 32.0)
	add_child(mi_mid)
	var super_crown := _make_slanted_tower_mesh(14.5, 14.5, 12.0, 26.0)
	var mi_crown := MeshInstance3D.new()
	mi_crown.mesh = super_crown
	mi_crown.material_override = mat_cyan
	mi_crown.position = Vector3(290.0, 126.0, 32.0)
	add_child(mi_crown)

	# 4. Slanted-Top Glass Tower (x=292, z=102, h=62m..78m beveled crown)
	var slant_mesh := _make_slanted_tower_mesh(24.0, 24.0, 60.0, 78.0)
	_add_glass_tower_mesh(Vector3(292.0, 0.0, 102.0), slant_mesh, mat_teal, Vector3(24.0, 72.0, 24.0))

	# 5. Secondary Rounded Glass Tower (x=326, z=72, h=58m)
	var cyl2 := CylinderMesh.new()
	cyl2.top_radius = 10.0
	cyl2.bottom_radius = 10.5
	cyl2.height = 58.0
	cyl2.radial_segments = 28
	_add_glass_tower_mesh(Vector3(326.0, 29.0, 72.0), cyl2, mat_blue, Vector3(20.0, 58.0, 20.0))

func _make_spire_pyramid(pos: Vector3, base_w: float, h: float, col: Color, rough: float = 0.45, metal: float = 0.35) -> void:
	var st := SurfaceTool.new()
	st.begin(Mesh.PRIMITIVE_TRIANGLES)
	var hw := base_w * 0.5
	var p0 := Vector3(-hw, 0.0, -hw)
	var p1 := Vector3( hw, 0.0, -hw)
	var p2 := Vector3( hw, 0.0,  hw)
	var p3 := Vector3(-hw, 0.0,  hw)
	var apex := Vector3(0.0, h, 0.0)
	var tris := [[p0, p1, apex], [p1, p2, apex], [p2, p3, apex], [p3, p0, apex]]
	for t in tris:
		var n: Vector3 = (t[1] - t[0]).cross(t[2] - t[0]).normalized()
		st.set_normal(n)
		for v in t:
			st.add_vertex(v)
	var mi := MeshInstance3D.new()
	mi.mesh = st.commit()
	var mat := StandardMaterial3D.new()
	mat.albedo_color = col
	mat.roughness = rough
	mat.metallic = metal
	mi.material_override = mat
	mi.position = pos
	mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_ON
	add_child(mi)

func _build_gothic_cathedral(cx: float, cz: float) -> void:
	# Pale, weathered Gothic limestone cathedral rising far above surrounding roofs
	var stone := Color(0.82, 0.79, 0.72)
	var stone_dark := Color(0.70, 0.67, 0.60)
	var copper_green := Color(0.24, 0.56, 0.46)
	var slate_roof := Color(0.25, 0.30, 0.36)
	var stained_glass := Color(0.22, 0.32, 0.62)
	var rose_glow := Color(0.78, 0.28, 0.42)

	# 1. Grand Nave (solid) + steep pitched Gothic roof
	_make_box(Vector3(cx, 14.0, cz), Vector3(18.0, 28.0, 44.0), stone, 0.86, 0.0, true)
	pvs_occluders.append(Rect2(cx - 12.0, cz - 24.0, 24.0, 48.0))
	_make_gable_prism(Vector3(cx, 33.5, cz), Vector3(19.2, 11.0, 44.4), slate_roof, 0.74, PI * 0.5)
	# Transept cross-arms
	_make_box(Vector3(cx, 12.5, cz - 4.0), Vector3(30.0, 25.0, 12.0), stone, 0.86, 0.0, true)
	_make_gable_prism(Vector3(cx, 29.0, cz - 4.0), Vector3(30.6, 8.5, 12.6), slate_roof, 0.74, 0.0)
	# Central crossing flèche spire (green copper)
	_make_spire_pyramid(Vector3(cx, 38.0, cz - 4.0), 3.6, 22.0, copper_green, 0.42, 0.38)

	# 2. Two tall square facade towers (z = cz + 20) with soaring green copper spires (64m total!)
	for side in [-1.0, 1.0]:
		var tx : float = cx + side * 8.2
		var tz := cz + 19.5
		_make_box(Vector3(tx, 20.0, tz), Vector3(8.4, 40.0, 8.4), stone, 0.85, 0.0, true)
		_make_box(Vector3(tx, 40.4, tz), Vector3(9.0, 1.0, 9.0), stone_dark, 0.86, 0.0, false)
		_make_spire_pyramid(Vector3(tx, 40.9, tz), 7.8, 25.0, copper_green, 0.40, 0.40)
		# Long pointed lancet windows on towers
		for wy in [14.0, 28.0]:
			_make_box(Vector3(tx, wy, tz + 4.26), Vector3(2.1, 7.5, 0.20), stained_glass, 0.14, 0.22, false)
			_make_gable_prism(Vector3(tx, wy + 4.5, tz + 4.26), Vector3(2.1, 1.8, 0.22), stained_glass, 0.14, PI * 0.5)
			_make_box(Vector3(tx + side * 4.26, wy, tz), Vector3(0.20, 7.5, 2.1), stained_glass, 0.14, 0.22, false)

	# 3. Three recessed Gothic entrance portals + Round Stained-Glass Rose Window over the doors
	for px in [-5.0, 0.0, 5.0]:
		var pw := 3.6 if px == 0.0 else 2.4
		var ph := 6.2 if px == 0.0 else 4.8
		_make_box(Vector3(cx + px, ph * 0.5, cz + 22.15), Vector3(pw, ph, 0.45), Color(0.18, 0.14, 0.12), 0.78, 0.0, false)
		_make_gable_prism(Vector3(cx + px, ph + 1.4, cz + 22.18), Vector3(pw + 0.4, 2.8, 0.48), stone_dark, 0.84, PI * 0.5)

	# Round Stained-Glass Rose Window centered over the main doors
	var rose_frame := CylinderMesh.new()
	rose_frame.top_radius = 4.6
	rose_frame.bottom_radius = 4.6
	rose_frame.height = 0.55
	rose_frame.radial_segments = 24
	var rf_mi := MeshInstance3D.new()
	rf_mi.mesh = rose_frame
	var rf_mat := StandardMaterial3D.new()
	rf_mat.albedo_color = stone_dark
	rf_mat.roughness = 0.84
	rf_mi.material_override = rf_mat
	rf_mi.position = Vector3(cx, 16.8, cz + 22.15)
	rf_mi.rotation.x = PI * 0.5
	add_child(rf_mi)

	var rose_glass := CylinderMesh.new()
	rose_glass.top_radius = 3.9
	rose_glass.bottom_radius = 3.9
	rose_glass.height = 0.65
	rose_glass.radial_segments = 24
	var rg_mi := MeshInstance3D.new()
	rg_mi.mesh = rose_glass
	var rg_mat := StandardMaterial3D.new()
	rg_mat.albedo_color = rose_glow
	rg_mat.emission_enabled = true
	rg_mat.emission = Color(0.85, 0.42, 0.52)
	rg_mat.emission_energy_multiplier = 0.75
	rg_mat.roughness = 0.12
	rg_mi.material_override = rg_mat
	rg_mi.position = Vector3(cx, 16.8, cz + 22.22)
	rg_mi.rotation.x = PI * 0.5
	add_child(rg_mi)

	# 4. Row of Flying Buttresses + Long Pointed Lancet Windows along BOTH sides of the nave
	for side in [-1.0, 1.0]:
		for i in range(6):
			var bz_pos := cz - 17.5 + float(i) * 7.0
			# Outer buttress pier + pinnacle
			var pier_x : float = cx + side * 14.5
			_make_box(Vector3(pier_x, 10.5, bz_pos), Vector3(2.2, 21.0, 2.0), stone_dark, 0.86, 0.0, true)
			_make_spire_pyramid(Vector3(pier_x, 21.0, bz_pos), 2.0, 4.5, stone, 0.84, 0.0)
			# Flying arch struts bridging pier to upper nave wall
			var arch := _make_box(Vector3(cx + side * 11.6, 17.5, bz_pos), Vector3(5.6, 1.1, 1.1), stone_dark, 0.86, 0.0, false)
			arch.rotation.z = side * -0.46
			var arch2 := _make_box(Vector3(cx + side * 11.6, 12.8, bz_pos), Vector3(5.6, 1.0, 1.0), stone_dark, 0.86, 0.0, false)
			arch2.rotation.z = side * -0.40
			# Long pointed nave lancet window between buttresses
			if i < 5:
				var wz := bz_pos + 3.5
				var wx : float = cx + side * 9.08
				_make_box(Vector3(wx, 14.5, wz), Vector3(0.22, 11.5, 2.2), stained_glass, 0.14, 0.22, false)
				_make_gable_prism(Vector3(wx, 21.2, wz), Vector3(0.24, 2.2, 2.2), stained_glass, 0.14, 0.0)

func _add_green_roof(cx: float, roof_y: float, cz: float, w: float, d: float, seed_id: int) -> void:
	# Narrow stone parapet edge all around the flat roof
	var stone_edge := Color(0.76, 0.74, 0.69)
	var edge_t := 0.55
	var edge_h := 0.65
	_make_box(Vector3(cx, roof_y + edge_h * 0.5, cz - d * 0.5 + edge_t * 0.5), Vector3(w, edge_h, edge_t), stone_edge, 0.86, 0.0, false)
	_make_box(Vector3(cx, roof_y + edge_h * 0.5, cz + d * 0.5 - edge_t * 0.5), Vector3(w, edge_h, edge_t), stone_edge, 0.86, 0.0, false)
	_make_box(Vector3(cx - w * 0.5 + edge_t * 0.5, roof_y + edge_h * 0.5, cz), Vector3(edge_t, edge_h, d - edge_t * 2.0), stone_edge, 0.86, 0.0, false)
	_make_box(Vector3(cx + w * 0.5 - edge_t * 0.5, roof_y + edge_h * 0.5, cz), Vector3(edge_t, edge_h, d - edge_t * 2.0), stone_edge, 0.86, 0.0, false)

	# Lush green roof grass bed inside the narrow stone edge
	var grass_shades := [Color(0.22, 0.48, 0.20), Color(0.26, 0.52, 0.22), Color(0.18, 0.44, 0.20)]
	_make_box(Vector3(cx, roof_y + 0.14, cz), Vector3(maxf(1.0, w - edge_t * 2.1), 0.28, maxf(1.0, d - edge_t * 2.1)), grass_shades[seed_id % 3], 0.92, 0.0, false)

	# Varied shrubs, small trees, and pink & yellow flower patches (no two roofs look the same)
	var shrub_col := Color(0.14, 0.36, 0.16)
	var tree_col := Color(0.16, 0.42, 0.18)
	var pink_col := Color(0.92, 0.42, 0.62)
	var yellow_col := Color(0.96, 0.84, 0.22)
	var count := 4 + (seed_id % 4)
	for i in range(count):
		var h1 := fmod(sin(float(seed_id * 31 + i * 17)) * 43758.5453, 1.0)
		var h2 := fmod(sin(float(seed_id * 53 + i * 29)) * 24634.6345, 1.0)
		if h1 < 0.0: h1 += 1.0
		if h2 < 0.0: h2 += 1.0
		var px := cx + (h1 - 0.5) * maxf(1.0, w - 3.2)
		var pz := cz + (h2 - 0.5) * maxf(1.0, d - 3.2)
		var kind := (seed_id + i) % 4
		if kind == 0:
			# Small rooftop tree (trunk + leafy canopy)
			_make_box(Vector3(px, roof_y + 1.1, pz), Vector3(0.32, 1.9, 0.32), Color(0.38, 0.26, 0.16), 0.90, 0.0, false)
			_make_box(Vector3(px, roof_y + 2.5, pz), Vector3(2.0, 1.7, 2.0), tree_col, 0.88, 0.0, false)
		elif kind == 1:
			# Shrub cluster
			_make_box(Vector3(px, roof_y + 0.65, pz), Vector3(1.8, 0.95, 1.6), shrub_col, 0.90, 0.0, false)
		elif kind == 2:
			# Pink flowers patch
			_make_box(Vector3(px, roof_y + 0.42, pz), Vector3(1.3, 0.42, 1.3), pink_col, 0.82, 0.0, false)
		else:
			# Yellow flowers patch
			_make_box(Vector3(px, roof_y + 0.42, pz), Vector3(1.3, 0.42, 1.3), yellow_col, 0.82, 0.0, false)

func _build_right_bank_courtyard_apartments() -> void:
	# Right-bank street grid + crosswalks serving the courtyard apartment blocks (x = 355..425)
	_make_box(Vector3(346.0, 0.03, 0.0), Vector3(14.0, 0.08, 300.0), Color(0.12, 0.125, 0.135), 0.85, 0.0, true)
	for z_road in [-120.0, -40.0, 40.0, 120.0]:
		_make_box(Vector3(382.0, 0.03, z_road), Vector3(88.0, 0.08, 12.0), Color(0.12, 0.125, 0.135), 0.85, 0.0, true)
		# Crisp white crosswalk stripes
		for s in range(5):
			_make_box(Vector3(354.0, 0.08, z_road - 4.0 + float(s) * 2.0), Vector3(3.2, 0.02, 0.9), Color(0.94, 0.94, 0.94), 0.60, 0.0, false)

	var brick_colors := [
		Color(0.64, 0.26, 0.20), # Red brick
		Color(0.48, 0.32, 0.22), # Brown brick
		Color(0.76, 0.62, 0.30)  # Yellow brick
	]
	var white_balc := Color(0.95, 0.94, 0.91)
	var win_dark := Color(0.12, 0.16, 0.22)
	var block_centers := [Vector2(382.0, -80.0), Vector2(382.0, 0.0), Vector2(382.0, 80.0)]

	for bi in range(block_centers.size()):
		var cx: float = block_centers[bi].x
		var cz: float = block_centers[bi].y
		var outer := 46.0
		var wing_d := 10.5
		var base_h := 11.5
		var tall_h := 15.0 # Some corners 1 floor taller!
		var bcol: Color = brick_colors[bi % 3]
		var bcol2: Color = brick_colors[(bi + 1) % 3]

		# 4 Perimeter wings forming a ring around an open 25m x 25m central courtyard
		var wings := [
			{"pos": Vector3(cx, 0.0, cz - (outer - wing_d) * 0.5), "w": outer - wing_d * 2.0, "d": wing_d, "h": base_h, "col": bcol},
			{"pos": Vector3(cx, 0.0, cz + (outer - wing_d) * 0.5), "w": outer - wing_d * 2.0, "d": wing_d, "h": base_h, "col": bcol2},
			{"pos": Vector3(cx - (outer - wing_d) * 0.5, 0.0, cz), "w": wing_d, "d": outer - wing_d * 2.0, "h": base_h, "col": bcol},
			{"pos": Vector3(cx + (outer - wing_d) * 0.5, 0.0, cz), "w": wing_d, "d": outer - wing_d * 2.0, "h": base_h, "col": bcol2}
		]
		for wi in range(wings.size()):
			var wg: Dictionary = wings[wi]
			var wp: Vector3 = wg["pos"]
			var wh: float = wg["h"]
			_make_box(Vector3(wp.x, wh * 0.5, wp.z), Vector3(wg["w"], wh, wg["d"]), wg["col"], 0.84, 0.0, true)
			_add_green_roof(wp.x, wh, wp.z, wg["w"], wg["d"], bi * 19 + wi * 7 + 1)
			# White balconies & windows on floors 2 & 3
			for fy in [4.6, 8.2]:
				if wg["w"] > wg["d"]:
					for bx_off in [-8.0, 0.0, 8.0]:
						_make_box(Vector3(wp.x + bx_off, fy, wp.z + wg["d"] * 0.5 + 0.45), Vector3(3.4, 0.95, 0.9), white_balc, 0.72, 0.0, false)
						_make_box(Vector3(wp.x + bx_off, fy, wp.z - wg["d"] * 0.5 - 0.45), Vector3(3.4, 0.95, 0.9), white_balc, 0.72, 0.0, false)
						_make_box(Vector3(wp.x + bx_off, fy + 0.7, wp.z + wg["d"] * 0.5 + 0.06), Vector3(2.2, 1.8, 0.14), win_dark, 0.12, 0.20, false)
				else:
					for bz_off in [-8.0, 0.0, 8.0]:
						_make_box(Vector3(wp.x + wg["w"] * 0.5 + 0.45, fy, wp.z + bz_off), Vector3(0.9, 0.95, 3.4), white_balc, 0.72, 0.0, false)
						_make_box(Vector3(wp.x - wg["w"] * 0.5 - 0.45, fy, wp.z + bz_off), Vector3(0.9, 0.95, 3.4), white_balc, 0.72, 0.0, false)
						_make_box(Vector3(wp.x - wg["w"] * 0.5 - 0.06, fy + 0.7, wp.z + bz_off), Vector3(0.14, 1.8, 2.2), win_dark, 0.12, 0.20, false)

		# 4 Corner blocks (alternate corners are 1 floor taller, each topped with its own varied Green Roof!)
		var corner_offs := [Vector2(-1, -1), Vector2(1, -1), Vector2(1, 1), Vector2(-1, 1)]
		for ci in range(4):
			var co: Vector2 = corner_offs[ci]
			var ccx := cx + co.x * (outer - wing_d) * 0.5
			var ccz := cz + co.y * (outer - wing_d) * 0.5
			var ch := tall_h if ((bi + ci) % 2 == 0) else base_h
			var ccol: Color = brick_colors[(bi + ci) % 3]
			_make_box(Vector3(ccx, ch * 0.5, ccz), Vector3(wing_d, ch, wing_d), ccol, 0.84, 0.0, true)
			_add_green_roof(ccx, ch, ccz, wing_d, wing_d, bi * 37 + ci * 13 + 5)
			_make_box(Vector3(ccx + co.x * (wing_d * 0.5 + 0.42), ch - 2.6, ccz), Vector3(0.85, 0.95, 3.8), white_balc, 0.72, 0.0, false)

		# Open Central Courtyard Garden: grass lawn, brick paths, small round pond, and trees
		_make_box(Vector3(cx, 0.06, cz), Vector3(25.0, 0.12, 25.0), Color(0.22, 0.48, 0.22), 0.90, 0.0, true)
		_make_box(Vector3(cx, 0.13, cz), Vector3(2.4, 0.04, 25.0), Color(0.62, 0.34, 0.24), 0.86, 0.0, false)
		_make_box(Vector3(cx, 0.13, cz), Vector3(25.0, 0.04, 2.4), Color(0.62, 0.34, 0.24), 0.86, 0.0, false)
		# Small round courtyard pond with stone rim
		var pond_rim := CylinderMesh.new()
		pond_rim.top_radius = 4.2
		pond_rim.bottom_radius = 4.4
		pond_rim.height = 0.36
		pond_rim.radial_segments = 24
		var pr_mi := MeshInstance3D.new()
		pr_mi.mesh = pond_rim
		var pr_mat := StandardMaterial3D.new()
		pr_mat.albedo_color = Color(0.68, 0.66, 0.62)
		pr_mat.roughness = 0.85
		pr_mi.material_override = pr_mat
		pr_mi.position = Vector3(cx, 0.18, cz)
		add_child(pr_mi)
		var pond_water := CylinderMesh.new()
		pond_water.top_radius = 3.6
		pond_water.bottom_radius = 3.6
		pond_water.height = 0.30
		pond_water.radial_segments = 24
		var pw_mi := MeshInstance3D.new()
		pw_mi.mesh = pond_water
		var pw_mat := StandardMaterial3D.new()
		pw_mat.albedo_color = Color(0.10, 0.42, 0.56, 0.92)
		pw_mat.roughness = 0.08
		pw_mat.metallic = 0.20
		pw_mi.material_override = pw_mat
		pw_mi.position = Vector3(cx, 0.22, cz)
		add_child(pw_mi)
		# Courtyard garden trees
		for ct in [Vector2(-7.5, -7.5), Vector2(7.5, -7.5), Vector2(-7.5, 7.5), Vector2(7.5, 7.5)]:
			_make_box(Vector3(cx + ct.x, 1.6, cz + ct.y), Vector3(0.45, 3.2, 0.45), Color(0.36, 0.24, 0.14), 0.90, 0.0, false)
			_make_box(Vector3(cx + ct.x, 4.1, cz + ct.y), Vector3(3.4, 2.8, 3.4), Color(0.16, 0.42, 0.18), 0.88, 0.0, false)

func _make_curved_roof(pos: Vector3, w: float, d: float, h: float, col: Color, rough: float = 0.42, metal: float = 0.14) -> void:
	# Multi-tier swept curved roof (upturned eaves + concave ridge) for Courtyard Chain halls
	_make_box(Vector3(pos.x, pos.y + 0.16, pos.z), Vector3(w + 1.5, 0.30, d + 1.4), col, rough, metal, false)
	_make_box(Vector3(pos.x, pos.y + 0.48, pos.z), Vector3(w + 0.55, 0.38, d + 0.55), col, rough, metal, false)
	_make_gable_prism(Vector3(pos.x, pos.y + 0.65 + h * 0.5, pos.z), Vector3(w - 0.15, h, d - 0.15), col, rough, 0.0)
	# Swept ridge beam & upturned corner tips
	_make_box(Vector3(pos.x, pos.y + 0.65 + h + 0.14, pos.z), Vector3(w + 0.35, 0.28, 0.42), col.lightened(0.08), rough, metal, false)
	for sx in [-1.0, 1.0]:
		for sz in [-1.0, 1.0]:
			_make_box(Vector3(pos.x + sx * (w * 0.5 + 0.72), pos.y + 0.34, pos.z + sz * (d * 0.5 + 0.65)), Vector3(0.65, 0.22, 0.65), col.lightened(0.10), rough, metal, false)

func _build_contour_hillside_neighborhood() -> void:
	# Mediterranean Coastal Contour-Development Neighborhood on a steep hill by the sea
	# Centered at (-280, 410) with golden sand beach & sea to the south
	var hx := -280.0
	var hz := 410.0

	# 1. Shimmering Sea & Strip of Golden Sand Beach at the bottom of the hill
	var sea_mat := StandardMaterial3D.new()
	sea_mat.albedo_color = Color(0.05, 0.34, 0.54, 0.90)
	sea_mat.roughness = 0.07
	sea_mat.metallic = 0.18
	sea_mat.transparency = BaseMaterial3D.TRANSPARENCY_ALPHA
	var sea_mi := MeshInstance3D.new()
	var sea_bm := BoxMesh.new()
	sea_bm.size = Vector3(360.0, 0.22, 260.0)
	sea_bm.material = sea_mat
	sea_mi.mesh = sea_bm
	sea_mi.position = Vector3(hx, -0.04, hz + 235.0)
	add_child(sea_mi)
	# Strip of warm golden sand along the base of the hillside
	_make_box(Vector3(hx, 0.08, hz + 106.0), Vector3(260.0, 0.22, 26.0), Color(0.89, 0.80, 0.58), 0.92, 0.0, true)

	# 2. Steep Terraced Hill Core + Concentric Contour Ring Streets (each 8m higher, like hiking-map rings)
	var tiers := [
		{"y": 8.0,  "r": 86.0, "houses": 14},
		{"y": 16.0, "r": 64.0, "houses": 11},
		{"y": 24.0, "r": 42.0, "houses": 8}
	]
	var hill_col := Color(0.46, 0.43, 0.34)
	var road_col := Color(0.70, 0.67, 0.60)
	var stone_wall_col := Color(0.64, 0.60, 0.53)
	var vine_col := Color(0.18, 0.46, 0.17)
	var house_cols := [
		Color(0.96, 0.95, 0.92), # White
		Color(0.94, 0.88, 0.76), # Cream
		Color(0.93, 0.75, 0.72)  # Soft Pink
	]
	var orange_tile := Color(0.82, 0.36, 0.16)
	var flat_roof_col := Color(0.93, 0.91, 0.86)
	var garden_grass := Color(0.24, 0.50, 0.20)

	# Solid terraced hill body (8m steps up to 32m summit)
	var tier_cyls := [
		{"r_bot": 100.0, "r_top": 90.0, "y": 4.0,  "h": 8.0},
		{"r_bot": 78.0,  "r_top": 68.0, "y": 12.0, "h": 8.0},
		{"r_bot": 56.0,  "r_top": 46.0, "y": 20.0, "h": 8.0},
		{"r_bot": 34.0,  "r_top": 24.0, "y": 28.0, "h": 8.0}
	]
	for tc in tier_cyls:
		var sb := StaticBody3D.new()
		sb.position = Vector3(hx, float(tc["y"]), hz)
		var mi := MeshInstance3D.new()
		var cm := CylinderMesh.new()
		cm.bottom_radius = float(tc["r_bot"])
		cm.top_radius = float(tc["r_top"])
		cm.height = float(tc["h"])
		cm.radial_segments = 32
		var mat := StandardMaterial3D.new()
		mat.albedo_color = hill_col
		mat.roughness = 0.92
		cm.material = mat
		mi.mesh = cm
		sb.add_child(mi)
		var cs := CollisionShape3D.new()
		var sh := CylinderShape3D.new()
		sh.radius = float(tc["r_top"])
		sh.height = float(tc["h"])
		cs.shape = sh
		sb.add_child(cs)
		add_child(sb)

	# 3. Contour Ring Streets + Houses + Small Gardens + Low Stone Walls & Vine Rows between every tier
	for ti in range(tiers.size()):
		var ty: float = float(tiers[ti]["y"])
		var tr: float = float(tiers[ti]["r"])
		var h_count: int = int(tiers[ti]["houses"])
		# Paved contour ring street around the hill at constant height ty (28 segments forming a smooth ring)
		var ring_segs := 28
		var seg_len := (TAU * tr) / float(ring_segs) + 0.9
		for s in range(ring_segs):
			var ang := (float(s) / float(ring_segs)) * TAU
			var rx := hx + cos(ang) * tr
			var rz := hz + sin(ang) * tr
			_make_box(Vector3(rx, ty + 0.12, rz), Vector3(6.8, 0.24, seg_len), road_col, 0.86, 0.0, true, -ang)
			# Low stone retaining wall on the uphill edge between this street and the next tier
			var wr := tr - 5.2
			var wx := hx + cos(ang) * wr
			var wz := hz + sin(ang) * wr
			var w_len := (TAU * wr) / float(ring_segs) + 0.5
			_make_box(Vector3(wx, ty + 0.65, wz), Vector3(0.75, 1.15, w_len), stone_wall_col, 0.90, 0.0, true, -ang)
			# Lines of green vines along the slope between the streets
			var vr := tr - 6.8
			var vx := hx + cos(ang) * vr
			var vz := hz + sin(ang) * vr
			_make_box(Vector3(vx, ty + 2.4, vz), Vector3(1.15, 1.25, w_len * 0.86), vine_col, 0.88, 0.0, false, -ang)
			_make_box(Vector3(vx, ty + 4.8, vz), Vector3(1.15, 1.20, w_len * 0.82), vine_col.darkened(0.08), 0.88, 0.0, false, -ang)

		# White, cream, and pink houses lining the outer/seaward side of each contour street
		# Low height (4.6-5.4m) so every tier looks cleanly out over the roofs of the tier below
		for hi in range(h_count):
			var ang := (float(hi) / float(h_count)) * TAU + float(ti) * 0.22
			var hr := tr + 5.8
			var px := hx + cos(ang) * hr
			var pz := hz + sin(ang) * hr
			var h_col: Color = house_cols[(ti * 5 + hi) % house_cols.size()]
			var hh := 4.4 + float((ti + hi) % 3) * 0.45
			var hw := 6.6
			var hd := 7.8
			var yaw := -ang
			# House body
			_make_box(Vector3(px, ty + hh * 0.5, pz), Vector3(hw, hh, hd), h_col, 0.82, 0.0, true, yaw)
			# Alternating orange clay tile gable roof vs flat whitewashed terrace roof
			if (ti + hi) % 2 == 0:
				_make_gable_prism(Vector3(px, ty + hh + 1.05, pz), Vector3(hw + 0.55, 2.1, hd + 0.55), orange_tile, 0.74, yaw)
			else:
				_make_box(Vector3(px, ty + hh + 0.28, pz), Vector3(hw + 0.25, 0.56, hd + 0.25), flat_roof_col, 0.80, 0.0, false, yaw)
			# Small garden beside every house (green lawn + flowering bush)
			var g_ang := ang + (TAU / float(h_count)) * 0.48
			var gx := hx + cos(g_ang) * (hr - 0.6)
			var gz := hz + sin(g_ang) * (hr - 0.6)
			_make_box(Vector3(gx, ty + 0.14, gz), Vector3(3.8, 0.24, 3.8), garden_grass, 0.92, 0.0, false, -g_ang)
			_make_box(Vector3(gx, ty + 0.85, gz), Vector3(1.5, 1.35, 1.5), vine_col, 0.88, 0.0, false, -g_ang)
			_make_box(Vector3(gx + 0.6, ty + 0.55, gz - 0.5), Vector3(0.75, 0.55, 0.75), Color(0.92, 0.42, 0.58), 0.85, 0.0, false)

	# 4. White Church with a Blue Dome crowning the top of the hill (y = 32.0)
	var sy := 32.0
	_make_box(Vector3(hx, sy + 0.18, hz), Vector3(26.0, 0.36, 26.0), road_col, 0.86, 0.0, true)
	# Whitewashed church nave & cross-wing
	_make_box(Vector3(hx, sy + 3.6, hz), Vector3(12.0, 7.2, 16.5), Color(0.98, 0.98, 0.97), 0.76, 0.0, true)
	_make_box(Vector3(hx, sy + 3.2, hz), Vector3(16.0, 6.4, 8.8), Color(0.98, 0.98, 0.97), 0.76, 0.0, true)
	# Arched doorway & bell-gable facade facing the sea (+Z)
	_make_box(Vector3(hx, sy + 1.8, hz + 8.35), Vector3(2.4, 3.4, 0.25), Color(0.14, 0.32, 0.62), 0.55, 0.05, false)
	_make_box(Vector3(hx, sy + 8.4, hz + 7.6), Vector3(4.2, 2.8, 0.85), Color(0.98, 0.98, 0.97), 0.76, 0.0, false)
	_make_box(Vector3(hx, sy + 10.6, hz + 7.6), Vector3(0.28, 1.8, 0.28), Color(0.96, 0.86, 0.38), 0.30, 0.75, false)
	_make_box(Vector3(hx, sy + 11.0, hz + 7.6), Vector3(1.1, 0.24, 0.24), Color(0.96, 0.86, 0.38), 0.30, 0.75, false)
	# Drum & Vivid Cobalt Blue Dome on top
	var drum_mi := MeshInstance3D.new()
	var drum_m := CylinderMesh.new()
	drum_m.top_radius = 4.2
	drum_m.bottom_radius = 4.4
	drum_m.height = 3.2
	drum_m.radial_segments = 24
	var white_m := StandardMaterial3D.new()
	white_m.albedo_color = Color(0.98, 0.98, 0.97)
	white_m.roughness = 0.72
	drum_m.material = white_m
	drum_mi.mesh = drum_m
	drum_mi.position = Vector3(hx, sy + 8.6, hz)
	add_child(drum_mi)
	var dome_mi := MeshInstance3D.new()
	var dome_m := SphereMesh.new()
	dome_m.radius = 4.35
	dome_m.height = 8.4
	dome_m.radial_segments = 28
	dome_m.rings = 16
	var blue_dome_mat := StandardMaterial3D.new()
	blue_dome_mat.albedo_color = Color(0.08, 0.34, 0.76)
	blue_dome_mat.roughness = 0.28
	blue_dome_mat.metallic = 0.12
	dome_m.material = blue_dome_mat
	dome_mi.mesh = dome_m
	dome_mi.position = Vector3(hx, sy + 10.2, hz)
	add_child(dome_mi)

func _build_courtyard_chain_neighborhood() -> void:
	# Traditional Courtyard Chain Neighborhood (centered at x = -60, z = 236..464)
	# Paved courtyards lined up on one straight path, separated by wide pass-through halls with curved teal roofs,
	# largest golden hall with two red maple trees in front, yellow ginkgo trees in courtyards,
	# long low red-walled side buildings with gray tile roofs, plus smaller plainer side chains & narrow lanes.
	var cx := -60.0
	var paved_col := Color(0.68, 0.66, 0.62)
	var path_col := Color(0.78, 0.75, 0.69)
	var red_wall := Color(0.66, 0.16, 0.13)
	var gray_tile := Color(0.28, 0.31, 0.35)
	var teal_roof := Color(0.10, 0.46, 0.48)
	var gold_roof := Color(0.88, 0.68, 0.14)
	var ginkgo_yellow := Color(0.94, 0.80, 0.14)
	var maple_red := Color(0.78, 0.13, 0.11)
	var trunk_col := Color(0.30, 0.20, 0.13)
	var plain_wall := Color(0.56, 0.54, 0.51)

	# 1. Main Central Courtyard Chain: 4 Paved Courtyards on one straight N-S axis
	var court_zs := [262.0, 318.0, 374.0, 430.0]
	for cz in court_zs:
		# Stone-paved courtyard & central straight walkway
		_make_box(Vector3(cx, 0.06, cz), Vector3(38.0, 0.12, 42.0), paved_col, 0.88, 0.0, true)
		_make_box(Vector3(cx, 0.13, cz), Vector3(6.2, 0.04, 42.0), path_col, 0.84, 0.0, false)
		# Long, low side buildings closing both East & West sides (red walls + gray tile roofs)
		for side in [-1.0, 1.0]:
			var sx : float = cx + side * 19.8
			_make_box(Vector3(sx, 2.1, cz), Vector3(6.2, 4.2, 40.0), red_wall, 0.82, 0.0, true)
			_make_gable_prism(Vector3(sx, 4.2 + 1.15, cz), Vector3(7.0, 2.3, 41.0), gray_tile, 0.76, PI * 0.5)
			# Decorative timber colonnade pillars facing inside the courtyard
			for pz_off in [-14.0, -7.0, 0.0, 7.0, 14.0]:
				_make_box(Vector3(cx + side * 16.4, 2.0, cz + pz_off), Vector3(0.38, 4.0, 0.38), red_wall.darkened(0.15), 0.78, 0.0, false)
		# Yellow ginkgo trees planted symmetrically inside each courtyard
		for g_side in [-1.0, 1.0]:
			var gx : float = cx + g_side * 10.5
			var gz : float = cz - 4.0
			_make_box(Vector3(gx, 1.7, gz), Vector3(0.45, 3.4, 0.45), trunk_col, 0.90, 0.0, false)
			_make_box(Vector3(gx, 4.3, gz), Vector3(4.2, 3.0, 4.2), ginkgo_yellow, 0.84, 0.0, false)
			_make_box(Vector3(gx, 5.8, gz), Vector3(2.8, 1.6, 2.8), ginkgo_yellow.lightened(0.08), 0.84, 0.0, false)

	# 2. Wide Pass-Through Halls separating each courtyard from the next (curved teal roofs; largest one golden!)
	var hall_zs := [236.0, 290.0, 346.0, 402.0, 458.0]
	for hi in range(hall_zs.size()):
		var hz: float = hall_zs[hi]
		var is_golden := (hi == 3) # Largest centerpiece hall at z = 402
		var hw := 36.0 if is_golden else 30.0
		var hd := 12.0 if is_golden else 9.6
		var hh := 6.2 if is_golden else 4.8
		var r_col: Color = gold_roof if is_golden else teal_roof
		var r_h := 3.6 if is_golden else 2.6
		# Raised stone plinth with central pass-through steps
		_make_box(Vector3(cx, 0.22, hz), Vector3(hw + 2.4, 0.44, hd + 2.4), path_col, 0.84, 0.0, false)
		# Left & right red hall wings leaving a wide 6.4m central pass-through portal so you walk/drive through to see the next courtyard
		var wing_w := (hw - 6.4) * 0.5
		for side in [-1.0, 1.0]:
			var wx : float = cx + side * (3.2 + wing_w * 0.5)
			_make_box(Vector3(wx, hh * 0.5, hz), Vector3(wing_w, hh, hd), red_wall, 0.80, 0.0, true)
		# Upper lintel beam spanning across the central pass-through doorway
		_make_box(Vector3(cx, hh - 0.85, hz), Vector3(7.0, 1.7, hd), red_wall.darkened(0.08), 0.80, 0.0, false)
		# Swept curved roof (teal for path halls, gleaming golden for the largest hall)
		_make_curved_roof(Vector3(cx, hh, hz), hw, hd, r_h, r_col, 0.28 if is_golden else 0.42, 0.35 if is_golden else 0.14)
		# Two vibrant red maple trees standing right in front of the largest golden hall
		if is_golden:
			for ms in [-1.0, 1.0]:
				var mx : float = cx + ms * 7.8
				var mz := hz - 10.2
				_make_box(Vector3(mx, 1.85, mz), Vector3(0.48, 3.7, 0.48), trunk_col, 0.90, 0.0, false)
				_make_box(Vector3(mx, 4.5, mz), Vector3(4.6, 3.2, 4.6), maple_red, 0.84, 0.0, false)
				_make_box(Vector3(mx, 6.2, mz), Vector3(3.0, 1.8, 3.0), maple_red.lightened(0.10), 0.84, 0.0, false)

	# 3. Smaller, Plainer Courtyard Chains on Both Sides (x = -114 & x = -6) with Narrow Lanes between them
	for lane_side in [-1.0, 1.0]:
		# Narrow stone-paved hutong lane separating main chain from side chain
		var lane_x : float = cx + lane_side * 26.8
		_make_box(Vector3(lane_x, 0.05, 347.0), Vector3(6.8, 0.10, 232.0), Color(0.58, 0.56, 0.52), 0.90, 0.0, true)
		var scx : float = cx + lane_side * 46.5
		for cz in court_zs:
			# Smaller plainer paved courtyard
			_make_box(Vector3(scx, 0.05, cz), Vector3(24.0, 0.10, 38.0), paved_col.darkened(0.06), 0.90, 0.0, true)
			# Low plain gray-brick side houses with gray tile roofs
			for s2 in [-1.0, 1.0]:
				var bx : float = scx + s2 * 12.2
				_make_box(Vector3(bx, 1.65, cz), Vector3(4.4, 3.3, 36.0), plain_wall, 0.88, 0.0, true)
				_make_gable_prism(Vector3(bx, 3.3 + 0.85, cz), Vector3(5.0, 1.7, 36.8), gray_tile, 0.82, PI * 0.5)
			# Simple low connecting hall between side courtyards (pass-through opening)
			var shz : float = cz - 26.0
			for s2 in [-1.0, 1.0]:
				_make_box(Vector3(scx + s2 * 7.5, 1.75, shz), Vector3(9.0, 3.5, 6.2), plain_wall, 0.88, 0.0, true)
			_make_box(Vector3(scx, 3.1, shz), Vector3(6.4, 0.8, 6.2), plain_wall, 0.88, 0.0, false)
			_make_gable_prism(Vector3(scx, 3.5 + 0.95, shz), Vector3(24.6, 1.9, 7.0), gray_tile, 0.82, 0.0)
			# Single yellow ginkgo tree in alternating side courtyards
			_make_box(Vector3(scx + lane_side * 4.5, 1.4, cz), Vector3(0.36, 2.8, 0.36), trunk_col, 0.90, 0.0, false)
			_make_box(Vector3(scx + lane_side * 4.5, 3.4, cz), Vector3(3.0, 2.2, 3.0), ginkgo_yellow, 0.86, 0.0, false)

func _build_open_world() -> void:
	# 1. Continuous Ground Plane (solid)
	_make_box(Vector3(0, -0.5, 0), Vector3(4000, 1.0, 4000), Color(0.24, 0.34, 0.19), 0.92, 0.0, true)

	# 2. Downtown 5x5 Dry Asphalt Avenues (using road_hd.glb if present, else crisp dry asphalt) + Solid Raised Sidewalks
	var has_road_glb := ResourceLoader.exists("res://assets/road_hd.glb")
	for i in range(-2, 3):
		var c := float(i) * 80.0
		# Road collision & base surface
		_make_box(Vector3(c, 0.02, 0), Vector3(16.0, 0.08, 420.0), Color(0.11, 0.115, 0.125), 0.85, 0.0, true)
		_make_box(Vector3(0, 0.02, c), Vector3(420.0, 0.08, 16.0), Color(0.11, 0.115, 0.125), 0.85, 0.0, true)
		if has_road_glb:
			for seg in range(-6, 7):
				var t_ns := _load_glb_normalized("res://assets/road_hd.glb", Vector3(16.0, 0.16, 32.0))
				if t_ns != null:
					var wrap_ns := Node3D.new()
					wrap_ns.position = Vector3(c, 0.06, float(seg) * 32.0)
					wrap_ns.add_child(t_ns)
					add_child(wrap_ns)
				var t_ew := _load_glb_normalized("res://assets/road_hd.glb", Vector3(16.0, 0.16, 32.0))
				if t_ew != null:
					var wrap_ew := Node3D.new()
					wrap_ew.position = Vector3(float(seg) * 32.0, 0.065, c)
					wrap_ew.rotation.y = PI * 0.5
					wrap_ew.add_child(t_ew)
					add_child(wrap_ew)
		# Solid raised sidewalks (0.26m tall — cars & Lucia climb solidly onto them!)
		for side in [-1, 1]:
			var off := float(side) * 10.2
			_make_box(Vector3(c + off, 0.13, 0), Vector3(3.8, 0.26, 420.0), Color(0.64, 0.65, 0.67), 0.84, 0.0, true)
			_make_box(Vector3(0, 0.13, c + off), Vector3(420.0, 0.26, 3.8), Color(0.64, 0.65, 0.67), 0.84, 0.0, true)

	# 3. Downtown Skyscrapers (real building_pack_1..6.glb with solid collision!)
	var b_idx := 0
	for bx in [-120.0, -40.0, 40.0, 120.0]:
		for bz in [-120.0, -40.0, 40.0, 120.0]:
			if bx == 40.0 and bz == -40.0:
				continue
			if bx == 120.0:
				if bz == -40.0:
					_build_gothic_cathedral(bx, bz)
				else:
					_build_paris_mansard_block(bx, bz, int(round((bz + 120.0) / 80.0)))
				continue
			b_idx += 1
			var pack_path := "res://assets/building_pack_%d.glb" % ((b_idx % 6) + 1)
			var bh := 28.0 + float((b_idx * 11) % 34)
			var b_node := _load_glb_normalized(pack_path, Vector3(26.0, bh, 26.0), "contain")
			if b_node != null:
				var wrap := StaticBody3D.new()
				wrap.position = Vector3(bx, 0.0, bz)
				wrap.add_child(b_node)
				var cs := CollisionShape3D.new()
				var sh := BoxShape3D.new()
				sh.size = Vector3(24.0, bh, 24.0)
				cs.shape = sh
				cs.position.y = bh * 0.5
				wrap.add_child(cs)
				add_child(wrap)
				tower_records.append({
					"node": b_node,
					"pos": Vector3(bx, 0.0, bz),
					"w": 26.0,
					"h": bh,
					"style": (b_idx % 6),
					"is_impostor": false
				})
				pvs_occluders.append(Rect2(bx - 11.2, bz - 11.2, 22.4, 22.4))
			else:
				_make_box(Vector3(bx, bh * 0.5, bz), Vector3(24.0, bh, 24.0), Color(0.45, 0.50, 0.58), 0.45, 0.2, true)
	# 3b. Park beside the Parisian Mansard Street (block x=40, z=-40) + Avenue Trees
	_make_box(Vector3(40.0, 0.06, -40.0), Vector3(48.0, 0.12, 48.0), Color(0.20, 0.44, 0.22), 0.90, 0.0, true)
	_make_box(Vector3(40.0, 0.13, -40.0), Vector3(4.5, 0.04, 48.0), Color(0.76, 0.72, 0.64), 0.88, 0.0, false)
	_make_box(Vector3(40.0, 0.13, -40.0), Vector3(48.0, 0.04, 4.5), Color(0.76, 0.72, 0.64), 0.88, 0.0, false)
	for p_pos in [Vector3(24.0, 0.12, -56.0), Vector3(56.0, 0.12, -56.0), Vector3(24.0, 0.12, -24.0), Vector3(56.0, 0.12, -24.0), Vector3(92.0, 0.0, -70.0), Vector3(92.0, 0.0, -10.0), Vector3(92.0, 0.0, 50.0), Vector3(92.0, 0.0, 110.0)]:
		var p_tree := _load_glb_normalized("res://assets/forest_trees_scene.glb", Vector3(11.0, 9.5, 11.0), "contain")
		if p_tree != null:
			_ground_forest_to_level(p_tree, 0.0, true)
			var ptw := Node3D.new()
			ptw.position = p_pos
			ptw.add_child(p_tree)
			add_child(ptw)
			
	# 4. CastleRiver Water & Old Town Left-Bank Gable-Roof Waterfront
	var river_mat := StandardMaterial3D.new()
	river_mat.albedo_color = Color(0.08, 0.32, 0.46, 0.88)
	river_mat.roughness = 0.08
	river_mat.metallic = 0.15
	river_mat.transparency = BaseMaterial3D.TRANSPARENCY_ALPHA
	var river_mi := MeshInstance3D.new()
	var river_plane := BoxMesh.new()
	river_plane.size = Vector3(70.0, 0.2, 440.0)
	river_plane.material = river_mat
	river_mi.mesh = river_plane
	river_mi.position = Vector3(230.0, -0.05, 0.0)
	add_child(river_mi)

	# Old Town Waterfront (4 blocks along x=179.4, stone quay wall at x=193.6)
	var wall_colors := [
		Color(0.76, 0.24, 0.20), # Red
		Color(0.88, 0.72, 0.26), # Yellow
		Color(0.28, 0.54, 0.36), # Green
		Color(0.86, 0.46, 0.20), # Orange
		Color(0.91, 0.89, 0.84)  # White
	]
	var roof_colors := [Color(0.64, 0.21, 0.14), Color(0.24, 0.31, 0.40)] # Red & slate-blue tiles
	var old_win_col := Color(0.12, 0.16, 0.22)
	var old_trim_col := Color(0.94, 0.92, 0.88)
	var block_starts := [-147.0, -67.0, 13.0, 93.0]
	for b in range(block_starts.size()):
		var z0: float = block_starts[b]
		# Stone quay wall along the water + waterfront promenade
		_make_box(Vector3(193.6, 0.75, z0 + 27.0), Vector3(2.0, 1.6, 54.0), Color(0.54, 0.53, 0.50), 0.88, 0.0, true)
		_make_box(Vector3(189.0, 0.08, z0 + 27.0), Vector3(7.2, 0.16, 54.0), Color(0.60, 0.58, 0.55), 0.86, 0.0, true)
		# Keep trees along the waterfront promenade
		for t_i in range(2):
			var wt := _load_glb_normalized("res://assets/forest_trees_scene.glb", Vector3(8.5, 7.8, 8.5), "contain")
			if wt != null:
				_ground_forest_to_level(wt, 0.0, true)
				var wtw := Node3D.new()
				wtw.position = Vector3(189.6, 0.16, z0 + 14.0 + float(t_i) * 26.0)
				wtw.add_child(wt)
				add_child(wtw)
		for h in range(8):
			var hz: float = z0 + 3.375 + float(h) * 6.75
			var floors: int = 3 + ((b * 7 + h * 3) % 3) # 3 to 5 floors
			var wall_h: float = float(floors) * 3.15
			var roof_h: float = 4.2 + float(h % 3) * 0.75 # Steep gable roof
			var wcol: Color = wall_colors[(b * 8 + h) % wall_colors.size()]
			var rcol: Color = roof_colors[(b + h) % 2]
			# Narrow house body (solid)
			_make_box(Vector3(179.4, wall_h * 0.5, hz), Vector3(11.2, wall_h, 6.65), wcol, 0.82, 0.0, true)
			# Visible painted triangle of wall under BOTH gable ends (+X waterfront & -X street)
			_make_gable_prism(Vector3(179.4, wall_h + roof_h * 0.5, hz), Vector3(11.42, roof_h, 6.50), wcol, 0.82)
			# Steep red or slate-blue tiled gable roof overhanging the slopes (leaving wall triangles exposed!)
			_make_gable_prism(Vector3(179.4, wall_h + roof_h * 0.5 + 0.22, hz), Vector3(11.26, roof_h + 0.34, 7.22), rcol, 0.74)
			# Multi-floor facade windows & street-level doorway facing the waterfront (+X) and street (-X)
			for side in [-1.0, 1.0]:
				var wx : float = 179.4 + side * 5.66
				_make_box(Vector3(wx, 1.25, hz), Vector3(0.16, 2.3, 1.35), Color(0.26, 0.17, 0.12), 0.75, 0.0, false)
				for fl in range(1, floors):
					var wy := float(fl) * 3.15 + 1.35
					for wj in [-1.65, 0.0, 1.65]:
						_make_box(Vector3(wx, wy, hz + wj), Vector3(0.16, 1.55, 0.92), old_win_col, 0.12, 0.20, false)
						_make_box(Vector3(wx + side * 0.03, wy - 0.82, hz + wj), Vector3(0.20, 0.14, 1.08), old_trim_col, 0.78, 0.0, false)
				# Small attic window centered in the gable triangle
				_make_box(Vector3(wx + side * 0.08, wall_h + roof_h * 0.38, hz), Vector3(0.18, 1.15, 0.88), old_win_col, 0.14, 0.18, false)
			# Small dormers & chimneys on steep roofs
			if h % 2 == 0:
				_make_box(Vector3(178.0, wall_h + roof_h * 0.76, hz + 1.7), Vector3(0.95, 2.3, 0.95), Color(0.58, 0.28, 0.22), 0.86, 0.0, false)
				_make_gable_prism(Vector3(181.2, wall_h + roof_h * 0.44, hz - 1.5), Vector3(2.1, 1.55, 1.65), rcol, 0.76, PI * 0.5)
				_make_box(Vector3(182.25, wall_h + roof_h * 0.36, hz - 1.5), Vector3(0.14, 0.95, 0.72), old_win_col, 0.14, 0.18, false)

	# 4b. Right-Bank Glass Curtain-Wall Skyline Towers (across CastleRiver)
	_build_right_bank_glass_towers()

	# 4c. Right-Bank Courtyard Apartment Blocks with Varied Green Roofs
	_build_right_bank_courtyard_apartments()

	# 4d. Coastal Contour-Development Hillside Neighborhood by the Sea
	_build_contour_hillside_neighborhood()

	# 4e. Traditional Courtyard Chain Neighborhood with Curved Teal/Golden Halls
	_build_courtyard_chain_neighborhood()

	# 5. Real 3D Landmarks (Cathedral, Stadium, Airport, Forest Waterfall House, Forest Trees)
	var landmarks := [
		{"glb": "res://assets/cathedral_mc.glb", "pos": Vector3(335.0, 0.0, 0.0), "size": Vector3(44.0, 34.0, 28.0)},
		{"glb": "res://assets/modern_stadium.glb", "pos": Vector3(340.0, 0.0, -220.0), "size": Vector3(120.0, 26.0, 94.0)},
		{"glb": "res://assets/international_airport.glb", "pos": Vector3(-525.0, 0.0, 200.0), "size": Vector3(120.0, 32.0, 180.0)},
		{"glb": "res://assets/boeing_c17b_globemaster.glb", "pos": Vector3(-420.0, 0.0, 190.0), "size": Vector3(50.0, 16.0, 52.0)},
		{"glb": "res://assets/forest_waterfall_house (1).glb", "pos": Vector3(95.0, 0.0, 505.0), "size": Vector3(110.0, 22.0, 110.0)}
	]
	for lm in landmarks:
		var lnode := _load_glb_normalized(lm["glb"], lm["size"], "contain")
		if lnode != null:
			if String(lm["glb"]).to_lower().contains("forest"):
				_ground_forest_to_level(lnode, 0.0, true)
			var lwrap := Node3D.new()
			lwrap.position = lm["pos"]
			lwrap.add_child(lnode)
			add_child(lwrap)

	# 6. Northern Always-Wet Glistening Mountains + Ground-Level 3D Forest Trees with Solid Trunk Colliders
	for m in range(18):
		var mx := -460.0 + float(m) * 56.0
		if absf(mx) < 55.0:
			continue
		var mz := -445.0 - float((m * 37) % 160)
		var mh := 24.0 + float((m * 19) % 34)
		_make_gable_prism(Vector3(mx, mh * 0.5, mz), Vector3(68.0, mh, 62.0), Color(0.18, 0.22, 0.24), 0.16, float(m) * 0.5)
	# Flat ground-level forest grass floor (y=0.0) so every tree & grass clump sits flush with zero floating gaps
	_make_box(Vector3(0.0, 0.01, -335.0), Vector3(600.0, 0.04, 150.0), Color(0.18, 0.36, 0.16), 0.94, 0.0, false)
	for t in range(14):
		var tx := -260.0 + float(t) * 40.0
		if absf(tx) < 34.0:
			continue
		var tz := -285.0 - float((t * 29) % 105)
		var fnode := _load_glb_normalized("res://assets/forest_trees_scene.glb", Vector3(22.0, 16.0, 22.0), "contain")
		if fnode != null:
			_ground_forest_to_level(fnode, 0.0, true)
			var twrap := StaticBody3D.new()
			twrap.position = Vector3(tx, 0.0, tz)
			twrap.add_child(fnode)
			var cs := CollisionShape3D.new()
			var cyl := CylinderShape3D.new()
			cyl.radius = 0.65
			cyl.height = 10.0
			cs.shape = cyl
			cs.position.y = 5.0
			twrap.add_child(cs)
			add_child(twrap)
	_setup_tower_impostors()

func _setup_tower_impostors() -> void:
	# Bake 1024x768 RGBA8 atlas once on load: 8 yaw directions (cols) x 6 tower styles (rows)
	# Each cell is 128x128 with 6px empty transparent padding so colors never bleed
	var atlas_w := 1024
	var atlas_h := 768
	var img := Image.create(atlas_w, atlas_h, false, Image.FORMAT_RGBA8)
	img.fill(Color(0.0, 0.0, 0.0, 0.0))
	var palettes := [
		[Color(0.42, 0.50, 0.62), Color(0.68, 0.78, 0.90)],
		[Color(0.56, 0.54, 0.50), Color(0.80, 0.78, 0.72)],
		[Color(0.32, 0.42, 0.54), Color(0.54, 0.70, 0.84)],
		[Color(0.48, 0.46, 0.44), Color(0.74, 0.72, 0.68)],
		[Color(0.28, 0.38, 0.48), Color(0.52, 0.68, 0.82)],
		[Color(0.52, 0.44, 0.38), Color(0.78, 0.70, 0.62)]
	]
	var pad := 6
	for row in range(6):
		var base_c: Color = palettes[row][0]
		var win_c: Color = palettes[row][1]
		for col in range(8):
			var angle := float(col) * (TAU / 8.0)
			var diag := absf(sin(2.0 * angle)) # 0 on cardinal face, 1 on 45-deg corner
			var ox := col * 128
			var oy := row * 128
			var inner_w := 128 - pad * 2
			var inner_h := 128 - pad * 2
			var half_w := int(round(float(inner_w) * (0.36 + 0.10 * diag)))
			var cx := ox + 64
			var ridge_x := cx + int(round(sin(angle) * float(half_w) * 0.25))
			var top_y := oy + pad + 10
			var bot_y := oy + 128 - pad
			var crown_y := top_y + 12 + (row % 3) * 5
			for py in range(top_y, bot_y):
				var t_y := float(py - top_y) / maxf(1.0, float(bot_y - top_y))
				var cur_hw := half_w
				if py < crown_y:
					cur_hw = int(float(half_w) * (0.45 if (row % 2 == 0) else 0.72))
				elif py < top_y + 6:
					cur_hw = 2
				var x0 := clampi(cx - cur_hw, ox + pad, ox + 128 - pad - 1)
				var x1 := clampi(cx + cur_hw, ox + pad, ox + 128 - pad - 1)
				var floor_band := ((py - top_y) % 7) >= 2 and ((py - top_y) % 7) <= 5
				for px in range(x0, x1 + 1):
					var side_shade := 0.88 if px < ridge_x else (0.72 if diag > 0.3 else 0.86)
					var col_band := ((px - x0) % 6) >= 1 and ((px - x0) % 6) <= 4
					var is_win := floor_band and col_band and py >= crown_y + 3 and py < bot_y - 8
					var c := win_c if is_win else base_c
					var v_grad := lerpf(1.05, 0.76, t_y)
					img.set_pixel(px, py, Color(c.r * side_shade * v_grad, c.g * side_shade * v_grad, c.b * side_shade * v_grad, 1.0))
	impostor_atlas_tex = ImageTexture.create_from_image(img)

	var sh := Shader.new()
	sh.code = """
shader_type spatial;
render_mode cull_disabled;
uniform sampler2D impostor_atlas : source_color, filter_linear_mipmap, repeat_disable;
varying vec4 v_custom;
void vertex() {
	v_custom = INSTANCE_CUSTOM;
}
void fragment() {
	vec2 uv = v_custom.xy + UV * v_custom.zw;
	vec4 tex = texture(impostor_atlas, uv);
	ALBEDO = tex.rgb;
	ALPHA = tex.a;
	ALPHA_SCISSOR_THRESHOLD = 0.5;
	ROUGHNESS = 0.55;
	METALLIC = 0.15;
}
"""
	var smat := ShaderMaterial.new()
	smat.shader = sh
	smat.set_shader_parameter("impostor_atlas", impostor_atlas_tex)

	var quad := QuadMesh.new()
	quad.size = Vector2(1.0, 1.0)
	quad.material = smat

	impostor_mm = MultiMesh.new()
	impostor_mm.transform_format = MultiMesh.TRANSFORM_3D
	impostor_mm.use_custom_data = true
	impostor_mm.mesh = quad
	impostor_mm.instance_count = max(1, tower_records.size())
	impostor_mm.visible_instance_count = 0

	impostor_mmi = MultiMeshInstance3D.new()
	impostor_mmi.multimesh = impostor_mm
	impostor_mmi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_OFF
	add_child(impostor_mmi)

func _is_point_occluded_by_buildings(cam_p: Vector3, tgt_p: Vector3) -> bool:
	if not occlusion_enabled:
		return false
	var d2d := Vector2(tgt_p.x - cam_p.x, tgt_p.z - cam_p.z)
	if d2d.length() < 55.0:
		return false
	# Same or adjacent 80m street-block cell -> always visible
	var sx := int(floor((cam_p.x + 600.0) / 80.0))
	var sz := int(floor((cam_p.z + 600.0) / 80.0))
	var tx := int(floor((tgt_p.x + 600.0) / 80.0))
	var tz := int(floor((tgt_p.z + 600.0) / 80.0))
	if abs(tx - sx) <= 1 and abs(tz - sz) <= 1:
		return false
	var p0 := Vector2(cam_p.x, cam_p.z)
	var p1 := Vector2(tgt_p.x, tgt_p.z)
	for r in pvs_occluders:
		var rect: Rect2 = r
		if rect.has_point(p0) or rect.has_point(p1):
			continue
		var dir := p1 - p0
		var tmin := 0.0
		var tmax := 1.0
		if absf(dir.x) < 0.0001:
			if p0.x < rect.position.x or p0.x > rect.end.x:
				continue
		else:
			var tx1 := (rect.position.x - p0.x) / dir.x
			var tx2 := (rect.end.x - p0.x) / dir.x
			if tx1 > tx2:
				var tmp := tx1
				tx1 = tx2
				tx2 = tmp
			tmin = maxf(tmin, tx1)
			tmax = minf(tmax, tx2)
			if tmin > tmax:
				continue
		if absf(dir.y) < 0.0001:
			if p0.y < rect.position.y or p0.y > rect.end.y:
				continue
		else:
			var ty1 := (rect.position.y - p0.y) / dir.y
			var ty2 := (rect.end.y - p0.y) / dir.y
			if ty1 > ty2:
				var tmp2 := ty1
				ty1 = ty2
				ty2 = tmp2
			tmin = maxf(tmin, ty1)
			tmax = minf(tmax, ty2)
			if tmin > tmax:
				continue
		if tmax >= tmin and tmax >= 0.0 and tmin <= 1.0:
			return true
	return false

func _update_tower_impostors_and_occlusion() -> void:
	if camera == null or impostor_mm == null:
		return
	var cp := camera.global_position
	var vis_imp := 0
	var pad_u := 6.0 / 1024.0
	var pad_v := 6.0 / 768.0
	var cell_u := 128.0 / 1024.0
	var cell_v := 128.0 / 768.0
	for rec in tower_records:
		var tpos: Vector3 = rec["pos"]
		var node: Node3D = rec["node"]
		var dist := Vector2(tpos.x - cp.x, tpos.z - cp.z).length()
		var was_imp: bool = rec["is_impostor"]
		var use_imp := false
		if impostors_enabled:
			use_imp = (dist > 130.0) if was_imp else (dist > 155.0)
		rec["is_impostor"] = use_imp
		var occluded := _is_point_occluded_by_buildings(cp, tpos)
		if occluded:
			node.visible = false
			continue
		if use_imp:
			node.visible = false
			var yaw := atan2(cp.x - tpos.x, cp.z - tpos.z)
			var dir_idx := int(floor(wrapf(yaw + PI / 8.0, 0.0, TAU) / (TAU / 8.0))) % 8
			var row: int = rec["style"]
			var w_proj: float = rec["w"] * (1.0 + 0.18 * absf(sin(2.0 * yaw)))
			var h_val: float = rec["h"]
			var b := Basis(Vector3.UP, yaw).scaled(Vector3(w_proj, h_val, 1.0))
			var xform := Transform3D(b, Vector3(tpos.x, h_val * 0.5, tpos.z))
			impostor_mm.set_instance_transform(vis_imp, xform)
			impostor_mm.set_instance_custom_data(vis_imp, Color(float(dir_idx) * cell_u + pad_u, float(row) * cell_v + pad_v, cell_u - 2.0 * pad_u, cell_v - 2.0 * pad_v))
			vis_imp += 1
		else:
			node.visible = true
	impostor_mm.visible_instance_count = vis_imp
	# Occlusion-cull hidden distant vehicles (never player car or cars within 55m; physics keeps running!)
	for i in range(vehicles.size()):
		var v: Dictionary = vehicles[i]
		var body: CharacterBody3D = v["body"]
		if i == active_vehicle_idx:
			body.visible = true
		else:
			body.visible = not _is_point_occluded_by_buildings(cp, body.global_position)

func _spawn_vehicles() -> void:
	for i in range(VEHICLE_FLEET.size()):
		var spec: Dictionary = VEHICLE_FLEET[i]
		var body := CharacterBody3D.new()
		body.position = Vector3(float(i % 4) * 7.5 - 10.0, 0.4, 12.0 + float(i / 4) * 16.0)
		if i == 0:
			body.position = Vector3(0.0, 0.4, 4.0)
		var cs := CollisionShape3D.new()
		var sh := BoxShape3D.new()
		sh.size = Vector3(spec["w"], spec["h"], spec["len"])
		cs.shape = sh
		cs.position.y = spec["h"] * 0.5
		body.add_child(cs)
		var vis: Node3D = null
		if i == active_vehicle_idx:
			vis = _load_glb_normalized(spec["glb"], Vector3(spec["w"], spec["h"], spec["len"]))
			if vis != null:
				body.add_child(vis)
				_upgrade_vehicle_materials(vis)
		add_child(body)
		vehicles.append({
			"body": body,
			"spec": spec,
			"speed": 0.0,
			"steer": 0.0,
			"vis": vis,
			"mass": 11500.0 if spec["is_bus"] else (2200.0 if spec["h"] > 1.65 else (980.0 if spec["len"] < 3.9 else 1580.0)),
			"vel_vec": Vector3.ZERO,
			"ang_vel": 0.0,
			"pitch": 0.0,
			"roll": 0.0,
			"pitch_vel": 0.0,
			"roll_vel": 0.0,
			"zones": {
				"front_bumper": 0.0, "rear_bumper": 0.0, "hood": 0.0, "trunk": 0.0,
				"fl_fender": 0.0, "fr_fender": 0.0, "rl_quarter": 0.0, "rr_quarter": 0.0,
				"l_door": 0.0, "r_door": 0.0, "roof": 0.0, "pillars": 0.0, "wheel_arches": 0.0
			},
			"mech": {
				"engine": 0.0, "transmission": 0.0, "suspension": 0.0,
				"steering": 0.0, "brakes": 0.0, "wheels": 0.0, "tyres": 0.0, "radiator": 0.0,
				"steer_pull": 0.0
			},
			"orig_meshes": {}, # mesh_instance_id -> Array of PackedVector3Array per surface
			"hit_cooldown": 0.0
		})

func _spawn_player() -> void:
	player_body = CharacterBody3D.new()
	player_body.position = Vector3(4.0, 0.5, 4.0)
	var cs := CollisionShape3D.new()
	var cap := CapsuleShape3D.new()
	cap.radius = 0.36
	cap.height = 1.72
	cs.shape = cap
	cs.position.y = 0.86
	player_body.add_child(cs)
	player_visual = _load_glb_normalized("res://assets/lucia.glb", Vector3(0.65, 1.72, 0.55))
	if player_visual != null:
		player_body.add_child(player_visual)
	player_body.visible = not in_vehicle
	add_child(player_body)

func _setup_camera() -> void:
	camera = Camera3D.new()
	camera.fov = 62.0
	camera.near = 0.25
	camera.far = 650.0
	camera.current = true
	add_child(camera)

func _setup_mobile_hud() -> void:
	hud_layer = CanvasLayer.new()
	add_child(hud_layer)

	# Top bar: Clock, Car Name, Speed, Live FPS & Draw Calls
	var top_panel := PanelContainer.new()
	top_panel.position = Vector2(16, 14)
	hud_layer.add_child(top_panel)
	var hbox := HBoxContainer.new()
	hbox.add_theme_constant_override("separation", 18)
	top_panel.add_child(hbox)
	lbl_car = Label.new()
	lbl_speed = Label.new()
	lbl_clock = Label.new()
	lbl_stats = Label.new()
	for l in [lbl_car, lbl_speed, lbl_clock, lbl_stats]:
		l.add_theme_font_size_override("font_size", 18)
		hbox.add_child(l)
	lbl_damage = Label.new()
	lbl_damage.add_theme_font_size_override("font_size", 16)
	lbl_damage.text = "DMG 0%"
	hbox.add_child(lbl_damage)

	# Action Buttons (Top-Right)
	var btn_box := HBoxContainer.new()
	btn_box.set_anchors_preset(Control.PRESET_TOP_RIGHT)
	btn_box.offset_left = -572
	btn_box.offset_top = 14
	btn_box.offset_right = -16
	btn_box.offset_bottom = 68
	btn_box.add_theme_constant_override("separation", 10)
	hud_layer.add_child(btn_box)
	_add_action_btn(btn_box, "CAR/FOOT", _toggle_vehicle)
	_add_action_btn(btn_box, "NEXT CAR", _next_vehicle)
	_add_action_btn(btn_box, "CAMERA", _cycle_camera)
	_add_action_btn(btn_box, "TIME +2H", func(): time_of_day_hours = fmod(time_of_day_hours + 2.0, 24.0))
	_add_action_btn(btn_box, "SETTINGS", _toggle_settings)

	# Graphics Settings Panel (Top-Right, below action buttons)
	settings_panel = PanelContainer.new()
	settings_panel.set_anchors_preset(Control.PRESET_TOP_RIGHT)
	settings_panel.offset_left = -380
	settings_panel.offset_top = 74
	settings_panel.offset_right = -16
	settings_panel.offset_bottom = 232
	settings_panel.visible = false
	hud_layer.add_child(settings_panel)
	var svbox := VBoxContainer.new()
	svbox.add_theme_constant_override("separation", 8)
	settings_panel.add_child(svbox)
	lbl_settings_title = Label.new()
	lbl_settings_title.text = "GRAPHICS QUALITY: 4K"
	lbl_settings_title.add_theme_font_size_override("font_size", 18)
	svbox.add_child(lbl_settings_title)
	var qbox := HBoxContainer.new()
	qbox.add_theme_constant_override("separation", 8)
	svbox.add_child(qbox)
	for qname in ["LOW", "MEDIUM", "HIGH", "4K"]:
		var qb := Button.new()
		qb.text = qname
		qb.custom_minimum_size = Vector2(80, 44)
		qb.pressed.connect(func(): _apply_graphics_quality(qname, true))
		qbox.add_child(qb)
		quality_buttons[qname] = qb
	var dbox := HBoxContainer.new()
	dbox.add_theme_constant_override("separation", 8)
	svbox.add_child(dbox)
	btn_impostors = Button.new()
	btn_impostors.text = "IMP: ON"
	btn_impostors.custom_minimum_size = Vector2(164, 44)
	btn_impostors.pressed.connect(func():
		impostors_enabled = not impostors_enabled
		btn_impostors.text = "IMP: ON" if impostors_enabled else "IMP: OFF"
	)
	dbox.add_child(btn_impostors)
	btn_occlusion = Button.new()
	btn_occlusion.text = "OCC: ON"
	btn_occlusion.custom_minimum_size = Vector2(164, 44)
	btn_occlusion.pressed.connect(func():
		occlusion_enabled = not occlusion_enabled
		btn_occlusion.text = "OCC: ON" if occlusion_enabled else "OCC: OFF"
	)
	dbox.add_child(btn_occlusion)
	var btn_repair := Button.new()
	btn_repair.text = "REPAIR"
	btn_repair.custom_minimum_size = Vector2(96, 42)
	btn_repair.pressed.connect(_repair_active_vehicle)
	dbox.add_child(btn_repair)
	var tbox := HBoxContainer.new()
	tbox.add_theme_constant_override("separation", 6)
	svbox.add_child(tbox)
	for tpair in [["DAWN", 6.25], ["DAY", 12.0], ["SUNSET", 18.25], ["NIGHT", 22.5]]:
		var tb := Button.new()
		tb.text = String(tpair[0])
		tb.custom_minimum_size = Vector2(78, 40)
		var target_h: float = float(tpair[1])
		tb.pressed.connect(func():
			time_of_day_hours = target_h
			_save_world_day_state()
		)
		tbox.add_child(tb)
	var btn_next_day := Button.new()
	btn_next_day.text = "+1 DAY"
	btn_next_day.custom_minimum_size = Vector2(88, 40)
	btn_next_day.pressed.connect(_advance_next_day)
	tbox.add_child(btn_next_day)

	# On-foot sleek translucent joystick (Bottom-Left)
	foot_controls = Control.new()
	foot_controls.set_anchors_preset(Control.PRESET_FULL_RECT)
	foot_controls.mouse_filter = Control.MOUSE_FILTER_IGNORE
	hud_layer.add_child(foot_controls)
	joy_base = ColorRect.new()
	joy_base.color = Color(0.08, 0.11, 0.16, 0.45)
	joy_base.size = Vector2(150, 150)
	joy_base.set_anchors_preset(Control.PRESET_BOTTOM_LEFT)
	joy_base.offset_left = 42
	joy_base.offset_top = -195
	joy_base.offset_right = 192
	joy_base.offset_bottom = -45
	joy_base.mouse_filter = Control.MOUSE_FILTER_IGNORE
	foot_controls.add_child(joy_base)
	joy_knob = ColorRect.new()
	joy_knob.color = Color(0.95, 0.97, 1.0, 0.85)
	joy_knob.size = Vector2(54, 54)
	joy_knob.position = Vector2(48, 48)
	joy_knob.mouse_filter = Control.MOUSE_FILTER_IGNORE
	joy_base.add_child(joy_knob)

	# Driving Pedals & Steering (Bottom-Left & Bottom-Right)
	drive_controls = Control.new()
	drive_controls.set_anchors_preset(Control.PRESET_FULL_RECT)
	drive_controls.mouse_filter = Control.MOUSE_FILTER_IGNORE
	hud_layer.add_child(drive_controls)
	_add_hold_btn(drive_controls, "◀", Rect2(36, -145, 96, 96), Control.PRESET_BOTTOM_LEFT, func(d): steer_left_pressed = d)
	_add_hold_btn(drive_controls, "▶", Rect2(148, -145, 96, 96), Control.PRESET_BOTTOM_LEFT, func(d): steer_right_pressed = d)
	_add_hold_btn(drive_controls, "BRAKE", Rect2(-248, -145, 100, 96), Control.PRESET_BOTTOM_RIGHT, func(d): brake_pressed = d)
	_add_hold_btn(drive_controls, "GAS", Rect2(-132, -165, 100, 116), Control.PRESET_BOTTOM_RIGHT, func(d): gas_pressed = d)

func _add_action_btn(parent: Control, txt: String, cb: Callable) -> void:
	var b := Button.new()
	b.text = txt
	b.custom_minimum_size = Vector2(102, 46)
	b.pressed.connect(cb)
	parent.add_child(b)

func _add_hold_btn(parent: Control, txt: String, rect: Rect2, preset: int, cb: Callable) -> void:
	var b := Button.new()
	b.text = txt
	b.set_anchors_preset(preset)
	b.offset_left = rect.position.x
	b.offset_top = rect.position.y
	b.offset_right = rect.position.x + rect.size.x
	b.offset_bottom = rect.position.y + rect.size.y
	b.button_down.connect(func(): cb.call(true))
	b.button_up.connect(func(): cb.call(false))
	parent.add_child(b)

func _toggle_settings() -> void:
	if settings_panel != null:
		settings_panel.visible = not settings_panel.visible

func _load_graphics_quality() -> void:
	var cfg := ConfigFile.new()
	var saved := "HIGH"
	if cfg.load("user://graphics_settings.cfg") == OK:
		saved = str(cfg.get_value("graphics", "quality", "4K"))
		current_day = maxi(1, int(cfg.get_value("world", "current_day", 1)))
		time_of_day_hours = fmod(maxf(0.0, float(cfg.get_value("world", "time_of_day_hours", 15.2))), 24.0)
	_apply_graphics_quality(saved, false)

func _save_world_day_state() -> void:
	var cfg := ConfigFile.new()
	cfg.load("user://graphics_settings.cfg")
	cfg.set_value("world", "current_day", current_day)
	cfg.set_value("world", "time_of_day_hours", time_of_day_hours)
	cfg.save("user://graphics_settings.cfg")

func _advance_next_day() -> void:
	current_day += 1
	time_of_day_hours = 8.0
	day_banner_timer = 3.0
	_save_world_day_state()

func _apply_graphics_quality(preset: String, save_cfg: bool) -> void:
	if not (preset in ["LOW", "MEDIUM", "HIGH", "4K"]):
		preset = "4K"
	quality_preset = preset
	var vp := get_viewport()
	var env: Environment = world_env.environment if world_env != null else null
	if preset == "LOW":
		vp.scaling_3d_scale = 0.65
		vp.msaa_3d = Viewport.MSAA_DISABLED
		vp.screen_space_aa = Viewport.SCREEN_SPACE_AA_DISABLED
		vp.mesh_lod_threshold = 4.0
		if sun_light != null:
			sun_light.shadow_enabled = false
		if env != null:
			env.glow_enabled = false
			env.adjustment_enabled = false
		if camera != null:
			camera.far = 360.0
	elif preset == "MEDIUM":
		vp.scaling_3d_scale = 0.85
		vp.msaa_3d = Viewport.MSAA_2X
		vp.screen_space_aa = Viewport.SCREEN_SPACE_AA_DISABLED
		vp.mesh_lod_threshold = 2.0
		RenderingServer.directional_shadow_atlas_set_size(1024, true)
		if sun_light != null:
			sun_light.shadow_enabled = true
			sun_light.directional_shadow_mode = DirectionalLight3D.SHADOW_PARALLEL_2_SPLITS
			sun_light.directional_shadow_max_distance = 90.0
		if env != null:
			env.glow_enabled = true
			env.glow_bloom = 0.12
			env.adjustment_enabled = false
		if camera != null:
			camera.far = 480.0
	elif preset == "HIGH":
		vp.scaling_3d_scale = 1.0
		vp.msaa_3d = Viewport.MSAA_2X
		vp.screen_space_aa = Viewport.SCREEN_SPACE_AA_FXAA
		vp.mesh_lod_threshold = 1.0
		RenderingServer.directional_shadow_atlas_set_size(2048, true)
		if sun_light != null:
			sun_light.shadow_enabled = true
			sun_light.directional_shadow_mode = DirectionalLight3D.SHADOW_PARALLEL_4_SPLITS
			sun_light.directional_shadow_max_distance = 135.0
		if env != null:
			env.glow_enabled = true
			env.glow_bloom = 0.18
			env.adjustment_enabled = true
		if camera != null:
			camera.far = 650.0
	else:
		vp.scaling_3d_scale = 1.25
		vp.msaa_3d = Viewport.MSAA_4X
		vp.screen_space_aa = Viewport.SCREEN_SPACE_AA_FXAA
		vp.mesh_lod_threshold = 0.5
		RenderingServer.directional_shadow_atlas_set_size(4096, true)
		if sun_light != null:
			sun_light.shadow_enabled = true
			sun_light.directional_shadow_mode = DirectionalLight3D.SHADOW_PARALLEL_4_SPLITS
			sun_light.directional_shadow_max_distance = 180.0
		if env != null:
			env.glow_enabled = true
			env.glow_bloom = 0.22
			env.adjustment_enabled = true
		if camera != null:
			camera.far = 850.0
	if lbl_settings_title != null:
		lbl_settings_title.text = "GRAPHICS QUALITY: " + preset
	for qname in quality_buttons.keys():
		var qb: Button = quality_buttons[qname]
		qb.text = ("[" + qname + "]") if qname == preset else qname
	if save_cfg:
		var cfg := ConfigFile.new()
		cfg.set_value("graphics", "quality", preset)
		cfg.save("user://graphics_settings.cfg")

func _toggle_vehicle() -> void:
	if in_vehicle == false:
		_ensure_vehicle_visual_loaded(active_vehicle_idx)
	in_vehicle = not in_vehicle
	player_body.visible = not in_vehicle
	if not in_vehicle:
		var vb: CharacterBody3D = vehicles[active_vehicle_idx]["body"]
		player_body.position = vb.position + Vector3(2.4, 0.4, 0.0)
	_update_control_visibility()

func _ensure_vehicle_visual_loaded(idx: int) -> void:
	if idx < 0 or idx >= vehicles.size():
		return
	var v: Dictionary = vehicles[idx]
	if v.get("vis", null) != null:
		return
	var spec: Dictionary = v["spec"]
	var vis := _load_glb_normalized(spec["glb"], Vector3(spec["w"], spec["h"], spec["len"]))
	if vis != null:
		(v["body"] as Node3D).add_child(vis)
		_upgrade_vehicle_materials(vis)
		v["vis"] = vis

func _next_vehicle() -> void:
	active_vehicle_idx = (active_vehicle_idx + 1) % vehicles.size()
	_ensure_vehicle_visual_loaded(active_vehicle_idx)
	in_vehicle = true
	player_body.visible = false
	camera_mode = 0
	_update_control_visibility()

func _cycle_camera() -> void:
	var max_modes: int = 4 if vehicles[active_vehicle_idx]["spec"]["is_bus"] else 3
	camera_mode = (camera_mode + 1) % max_modes

func _update_control_visibility() -> void:
	if drive_controls:
		drive_controls.visible = in_vehicle
	if foot_controls:
		foot_controls.visible = not in_vehicle

func _input(event: InputEvent) -> void:
	if event is InputEventScreenTouch:
		var pos: Vector2 = event.position
		var joy_rect := joy_base.get_global_rect().grow(30.0)
		if event.pressed:
			if not in_vehicle and joy_touch_id == -1 and joy_rect.has_point(pos):
				joy_touch_id = event.index
				_update_joy(pos)
			elif look_touch_id == -1 and pos.y > 90.0:
				look_touch_id = event.index
				last_look_pos = pos
		else:
			if event.index == joy_touch_id:
				joy_touch_id = -1
				joy_vec = Vector2.ZERO
				joy_knob.position = Vector2(48, 48)
			elif event.index == look_touch_id:
				look_touch_id = -1
	elif event is InputEventScreenDrag:
		if event.index == joy_touch_id:
			_update_joy(event.position)
		elif event.index == look_touch_id:
			var delta: Vector2 = event.position - last_look_pos
			last_look_pos = event.position
			cam_yaw_offset -= delta.x * 0.005
			cam_pitch = clampf(cam_pitch + delta.y * 0.004, -0.25, 1.05)

func _update_joy(pos: Vector2) -> void:
	var center := joy_base.get_global_rect().get_center()
	var diff := pos - center
	var max_r := 62.0
	if diff.length() > max_r:
		diff = diff.normalized() * max_r
	joy_vec = diff / max_r
	joy_knob.position = Vector2(48, 48) + diff * 0.75

func _physics_process(delta: float) -> void:
	_update_day_night(delta)
	if in_vehicle:
		_step_vehicle(delta)
	else:
		_step_player(delta)
	for vi in range(vehicles.size()):
		var ov: Dictionary = vehicles[vi]
		ov["hit_cooldown"] = maxf(0.0, ov["hit_cooldown"] - delta)
		if vi == active_vehicle_idx and in_vehicle:
			continue
		var ovel: Vector3 = ov["vel_vec"]
		var oang: float = ov["ang_vel"]
		if ovel.length() > 0.15 or absf(oang) > 0.02:
			var obody: CharacterBody3D = ov["body"]
			obody.velocity.x = ovel.x
			obody.velocity.z = ovel.z
			obody.velocity.y = -0.5 if obody.is_on_floor() else (obody.velocity.y - 18.0 * delta)
			obody.rotation.y += oang * delta
			obody.move_and_slide()
			ov["vel_vec"] = ovel * exp(-delta * 3.8)
			ov["ang_vel"] = oang * exp(-delta * 4.2)
		var ovis: Node3D = ov.get("vis", null)
		if ovis != null and (absf(ov["pitch"]) > 0.002 or absf(ov["roll"]) > 0.002 or absf(ov["pitch_vel"]) > 0.002 or absf(ov["roll_vel"]) > 0.002):
			ov["pitch_vel"] += (-ov["pitch"] * 45.0 - ov["pitch_vel"] * 6.5) * delta
			ov["roll_vel"] += (-ov["roll"] * 42.0 - ov["roll_vel"] * 6.0) * delta
			ov["pitch"] = clampf(ov["pitch"] + ov["pitch_vel"] * delta, -0.22, 0.22)
			ov["roll"] = clampf(ov["roll"] + ov["roll_vel"] * delta, -0.25, 0.25)
			ovis.rotation.x = ov["pitch"]
			ovis.rotation.z = ov["roll"]
	_step_crash_fx(delta)
	_update_camera(delta)
	_update_tower_impostors_and_occlusion()
	_update_hud()

func _update_day_night(delta: float) -> void:
	time_of_day_hours += delta * 0.035
	if time_of_day_hours >= 24.0:
		time_of_day_hours = fmod(time_of_day_hours, 24.0)
		current_day += 1
		day_banner_timer = 3.0
		_save_world_day_state()
	if day_banner_timer > 0.0:
		day_banner_timer = maxf(0.0, day_banner_timer - delta)
	var sun_angle := (time_of_day_hours - 6.0) * (TAU / 24.0)
	var pitch := -sin(sun_angle) * 1.15
	sun_light.rotation = Vector3(pitch, sun_angle * 0.5 + 0.6, 0.0)
	var day_f := clampf(sin(sun_angle) * 1.4, 0.0, 1.0)
	var sunset_f := clampf(1.0 - absf(sin(sun_angle) - 0.15) * 4.0, 0.0, 1.0)
	var wd := (current_day - 1) % 7
	var warm_tint := 0.10 if (wd == 3 or wd == 6) else 0.0
	sun_light.light_energy = lerpf(0.18, 1.75, day_f)
	sun_light.light_color = Color(1.0, 0.96, 0.90).lerp(Color(1.0, 0.54, 0.24), clampf(sunset_f + warm_tint, 0.0, 1.0))
	sky_mat.sky_top_color = Color(0.03, 0.05, 0.12).lerp(Color(0.18, 0.44, 0.82), day_f)
	sky_mat.sky_horizon_color = Color(0.06, 0.09, 0.18).lerp(Color(0.68, 0.82, 0.96), day_f).lerp(Color(0.98, 0.56, 0.28), clampf(sunset_f * 0.8 + warm_tint * 0.5, 0.0, 1.0))

func _setup_crash_fx_pools() -> void:
	# Pooled debris / sparks / glass / dust (fixed 28 sleeping instances — zero runtime GC!)
	var box_m := BoxMesh.new()
	box_m.size = Vector3(0.24, 0.14, 0.28)
	for i in range(MAX_DEBRIS):
		var mi := MeshInstance3D.new()
		mi.mesh = box_m
		var mat := StandardMaterial3D.new()
		mat.albedo_color = Color(1.0, 0.72, 0.22)
		mat.roughness = 0.35
		mat.metallic = 0.6
		mi.material_override = mat
		mi.visible = false
		add_child(mi)
		debris_pool.append({"node": mi, "mat": mat, "vel": Vector3.ZERO, "rot_vel": Vector3.ZERO, "life": 0.0, "active": false})

	# Pooled tyre skid marks (36 flat dark decals)
	var skid_m := BoxMesh.new()
	skid_m.size = Vector3(0.32, 0.015, 1.35)
	var skid_mat := StandardMaterial3D.new()
	skid_mat.albedo_color = Color(0.05, 0.05, 0.06, 0.72)
	skid_mat.roughness = 0.92
	skid_mat.transparency = BaseMaterial3D.TRANSPARENCY_ALPHA
	skid_m.material = skid_mat
	for i in range(MAX_SKIDMARKS):
		var smi := MeshInstance3D.new()
		smi.mesh = skid_m
		smi.visible = false
		add_child(smi)
		skid_pool.append(smi)

func _setup_crash_audio() -> void:
	crash_audio_player = AudioStreamPlayer.new()
	var gen := AudioStreamGenerator.new()
	gen.mix_rate = 22050.0
	gen.buffer_length = 0.25
	crash_audio_player.stream = gen
	crash_audio_player.volume_db = -6.0
	add_child(crash_audio_player)
	crash_audio_player.play()
	crash_audio_pb = crash_audio_player.get_stream_playback() as AudioStreamGeneratorPlayback

func _play_crash_sound(intensity: float, has_glass: bool) -> void:
	if crash_audio_pb == null:
		return
	var frames := mini(crash_audio_pb.get_frames_available(), int(22050.0 * clampf(0.08 + intensity * 0.14, 0.08, 0.22)))
	if frames <= 0:
		return
	var amp := clampf(0.25 + intensity * 0.65, 0.2, 0.95)
	for i in range(frames):
		var t := float(i) / float(frames)
		var env := exp(-t * 5.5)
		var crunch := (randf() * 2.0 - 1.0) * 0.55 + sin(float(i) * 0.055) * 0.45
		var glass := (sin(float(i) * 0.78) * 0.35 + (randf() * 2.0 - 1.0) * 0.25) * exp(-t * 11.0) if has_glass else 0.0
		var s := clampf((crunch + glass) * env * amp, -0.95, 0.95)
		crash_audio_pb.push_frame(Vector2(s, s))

func _spawn_impact_fx(world_pos: Vector3, normal: Vector3, intensity: float, spawn_glass: bool, spawn_dust: bool) -> void:
	var count := clampi(int(round(3.0 + intensity * 7.0)), 3, 10)
	var spawned := 0
	for item in debris_pool:
		if item["active"]:
			continue
		var mi: MeshInstance3D = item["node"]
		var mat: StandardMaterial3D = item["mat"]
		var kind := spawned % 4
		if kind == 0:
			# Metal sparks
			mat.albedo_color = Color(1.0, 0.78, 0.24)
			mat.emission_enabled = true
			mat.emission = Color(1.0, 0.62, 0.14)
			mat.emission_energy_multiplier = 2.4
			mi.scale = Vector3(0.45, 0.35, 0.95)
		elif kind == 1 and spawn_glass:
			# Shattered glass shard
			mat.albedo_color = Color(0.75, 0.90, 0.98)
			mat.emission_enabled = false
			mi.scale = Vector3(0.55, 0.18, 0.55)
		elif kind == 2 and spawn_dust:
			# Dust / radiator puff
			mat.albedo_color = Color(0.72, 0.70, 0.66)
			mat.emission_enabled = false
			mi.scale = Vector3(1.6, 1.4, 1.6)
		else:
			# Detached car panel/bumper piece
			mat.albedo_color = Color(0.18, 0.20, 0.24)
			mat.emission_enabled = false
			mi.scale = Vector3(1.1 + intensity * 0.8, 0.35, 0.9 + intensity * 0.6)
		mi.global_position = world_pos + normal * 0.18
		var spread := Vector3(randf_range(-1.0, 1.0), randf_range(0.35, 1.25), randf_range(-1.0, 1.0)).normalized()
		item["vel"] = (normal * 0.65 + spread * 0.75).normalized() * (4.5 + intensity * 11.5)
		item["rot_vel"] = Vector3(randf_range(-8.0, 8.0), randf_range(-8.0, 8.0), randf_range(-8.0, 8.0))
		item["life"] = 0.55 + intensity * 0.85
		item["active"] = true
		mi.visible = true
		spawned += 1
		if spawned >= count:
			break

func _spawn_skidmark(pos: Vector3, yaw: float) -> void:
	if skid_pool.is_empty():
		return
	var smi: MeshInstance3D = skid_pool[skid_cursor % skid_pool.size()]
	skid_cursor += 1
	smi.global_position = Vector3(pos.x, 0.085, pos.z)
	smi.rotation = Vector3(0.0, yaw, 0.0)
	smi.visible = true

func _step_crash_fx(delta: float) -> void:
	if cam_shake_amp > 0.001:
		cam_shake_amp = maxf(0.0, cam_shake_amp - delta * 2.8)
	for item in debris_pool:
		if not item["active"]:
			continue
		item["life"] -= delta
		var mi: MeshInstance3D = item["node"]
		if item["life"] <= 0.0:
			item["active"] = false
			mi.visible = false
			continue
		var vel: Vector3 = item["vel"]
		vel.y -= 18.0 * delta
		mi.global_position += vel * delta
		mi.rotation += item["rot_vel"] * delta
		if mi.global_position.y < 0.08:
			mi.global_position.y = 0.08
			vel.y = absf(vel.y) * 0.35
			vel.x *= 0.72
			vel.z *= 0.72
		item["vel"] = vel

func _deform_vehicle_mesh_at_impact(v: Dictionary, world_hit: Vector3, world_normal: Vector3, intensity: float) -> void:
	var vis: Node3D = v.get("vis", null)
	if vis == null:
		return
	var radius := clampf(0.68 + intensity * 0.62, 0.68, 1.42)
	var max_push := clampf(0.08 + intensity * 0.24, 0.06, 0.32)
	var orig_map: Dictionary = v["orig_meshes"]
	_deform_mesh_recursive(vis, world_hit, world_normal, radius, max_push, orig_map)

func _deform_mesh_recursive(node: Node, world_hit: Vector3, world_normal: Vector3, radius: float, max_push: float, orig_map: Dictionary) -> void:
	if node is MeshInstance3D:
		var mi := node as MeshInstance3D
		var lname := mi.name.to_lower()
		# Never stretch/destroy wheels; only deform nearby body/bumper/door/fender/hood/trunk/roof/pillar meshes
		if mi.mesh != null and not ("wheel" in lname or "tire" in lname or "tyre" in lname or "rim" in lname):
			var inv_xform := mi.global_transform.affine_inverse()
			var local_hit: Vector3 = inv_xform * world_hit
			var local_dir: Vector3 = (inv_xform.basis * (-world_normal)).normalized()
			var scale_mag := maxf(0.05, mi.global_transform.basis.get_scale().length() / 1.732)
			var local_radius := radius / scale_mag
			var local_max_push := max_push / scale_mag
			var aabb := mi.mesh.get_aabb().grow(local_radius)
			if aabb.has_point(local_hit):
				var mi_id := mi.get_instance_id()
				var sc := mi.mesh.get_surface_count()
				var orig_surfs: Array = orig_map.get(mi_id, [])
				var new_mesh := ArrayMesh.new()
				var any_deformed := false
				for s in range(sc):
					var arrays := mi.mesh.surface_get_arrays(s)
					if arrays.is_empty():
						continue
					var verts: PackedVector3Array = arrays[Mesh.ARRAY_VERTEX]
					if verts.is_empty():
						continue
					if orig_surfs.size() <= s:
						orig_surfs.append(verts.duplicate())
					var orig_v: PackedVector3Array = orig_surfs[s]
					var modified := false
					for vi in range(verts.size()):
						var p: Vector3 = verts[vi]
						var d := p.distance_to(local_hit)
						if d < local_radius:
							var falloff := pow(1.0 - (d / local_radius), 2.0)
							var ripple := 1.0 + 0.18 * sin(p.x * 14.0 + p.y * 11.0 + p.z * 9.0)
							var cand := p + local_dir * (local_max_push * falloff * ripple)
							# Hard anti-explosion clamp relative to original undeformed geometry
							var disp := cand - orig_v[vi]
							var hard_cap := 0.34 / scale_mag
							if disp.length() > hard_cap:
								cand = orig_v[vi] + disp.normalized() * hard_cap
							verts[vi] = cand
							modified = true
					if modified:
						arrays[Mesh.ARRAY_VERTEX] = verts
						any_deformed = true
					var mat := mi.get_active_material(s)
					new_mesh.add_surface_from_arrays(Mesh.PRIMITIVE_TRIANGLES, arrays)
					if mat != null:
						new_mesh.surface_set_material(new_mesh.get_surface_count() - 1, mat)
				orig_map[mi_id] = orig_surfs
				if any_deformed and new_mesh.get_surface_count() > 0:
					mi.mesh = new_mesh
	for ch in node.get_children():
		_deform_mesh_recursive(ch, world_hit, world_normal, radius, max_push, orig_map)

func _apply_localized_crash_damage(v: Dictionary, world_hit: Vector3, world_normal: Vector3, impact_speed: float, other_v: Dictionary) -> void:
	if impact_speed < 3.2:
		return
	var body: CharacterBody3D = v["body"]
	var spec: Dictionary = v["spec"]
	var intensity := clampf((impact_speed - 3.0) / 26.0, 0.08, 1.0)
	var local_hit := body.to_local(world_hit)
	var half_l: float = spec["len"] * 0.5
	var half_w: float = spec["w"] * 0.5
	var h_val: float = spec["h"]
	var zones: Dictionary = v["zones"]
	var mech: Dictionary = v["mech"]

	# Identify strictly which localized zone(s) around the contact point receive damage
	var front_zone := local_hit.z > half_l * 0.35
	var rear_zone := local_hit.z < -half_l * 0.35
	var left_zone := local_hit.x > half_w * 0.30
	var right_zone := local_hit.x < -half_w * 0.30
	var roof_zone := local_hit.y > h_val * 0.72
	var wheel_zone := local_hit.y < h_val * 0.45

	if roof_zone:
		zones["roof"] = clampf(zones["roof"] + intensity * 0.55, 0.0, 1.0)
		zones["pillars"] = clampf(zones["pillars"] + intensity * 0.45, 0.0, 1.0)
	elif front_zone:
		zones["front_bumper"] = clampf(zones["front_bumper"] + intensity * 0.65, 0.0, 1.0)
		zones["hood"] = clampf(zones["hood"] + intensity * 0.42, 0.0, 1.0)
		if left_zone:
			zones["fl_fender"] = clampf(zones["fl_fender"] + intensity * 0.55, 0.0, 1.0)
			if wheel_zone:
				mech["steering"] = clampf(mech["steering"] + intensity * 0.35, 0.0, 1.0)
				mech["steer_pull"] = clampf(mech["steer_pull"] + intensity * 0.14, -0.35, 0.35)
		elif right_zone:
			zones["fr_fender"] = clampf(zones["fr_fender"] + intensity * 0.55, 0.0, 1.0)
			if wheel_zone:
				mech["steering"] = clampf(mech["steering"] + intensity * 0.35, 0.0, 1.0)
				mech["steer_pull"] = clampf(mech["steer_pull"] - intensity * 0.14, -0.35, 0.35)
		# Front impacts affect engine & radiator progressively
		if intensity > 0.25:
			mech["radiator"] = clampf(mech["radiator"] + intensity * 0.45, 0.0, 1.0)
			mech["engine"] = clampf(mech["engine"] + intensity * 0.38, 0.0, 1.0)
			mech["transmission"] = clampf(mech["transmission"] + intensity * 0.22, 0.0, 1.0)
	elif rear_zone:
		zones["rear_bumper"] = clampf(zones["rear_bumper"] + intensity * 0.65, 0.0, 1.0)
		zones["trunk"] = clampf(zones["trunk"] + intensity * 0.42, 0.0, 1.0)
		if left_zone:
			zones["rl_quarter"] = clampf(zones["rl_quarter"] + intensity * 0.55, 0.0, 1.0)
		elif right_zone:
			zones["rr_quarter"] = clampf(zones["rr_quarter"] + intensity * 0.55, 0.0, 1.0)
	else:
		# Side impact -> ONLY the impacted side door & wheel arch!
		if left_zone:
			zones["l_door"] = clampf(zones["l_door"] + intensity * 0.60, 0.0, 1.0)
		else:
			zones["r_door"] = clampf(zones["r_door"] + intensity * 0.60, 0.0, 1.0)
	if wheel_zone:
		zones["wheel_arches"] = clampf(zones["wheel_arches"] + intensity * 0.45, 0.0, 1.0)
		mech["suspension"] = clampf(mech["suspension"] + intensity * 0.32, 0.0, 1.0)
		mech["wheels"] = clampf(mech["wheels"] + intensity * 0.28, 0.0, 1.0)
		mech["tyres"] = clampf(mech["tyres"] + intensity * 0.25, 0.0, 1.0)
		mech["brakes"] = clampf(mech["brakes"] + intensity * 0.20, 0.0, 1.0)

	# Localized contact-point vertex deformation (never global!)
	_deform_vehicle_mesh_at_impact(v, world_hit, world_normal, intensity)

	# Realistic angular impulse & suspension shock from contact lever arm
	var r_arm := world_hit - body.global_position
	var mass: float = v["mass"]
	var inertia_y := maxf(800.0, mass * (spec["len"] * spec["len"] + spec["w"] * spec["w"]) / 12.0)
	var j_mag := impact_speed * mass * 0.65
	var torque_y := (r_arm.x * world_normal.z - r_arm.z * world_normal.x) * j_mag
	v["ang_vel"] = clampf(v["ang_vel"] + torque_y / inertia_y, -4.5, 4.5)
	v["pitch_vel"] += (1.0 if front_zone else (-1.0 if rear_zone else 0.0)) * intensity * 2.2
	v["roll_vel"] += (1.0 if left_zone else (-1.0 if right_zone else 0.0)) * intensity * 2.4

	# FX + Audio + Camera Shake
	var is_player_car := (v == vehicles[active_vehicle_idx])
	_spawn_impact_fx(world_hit, world_normal, intensity, intensity > 0.42, true)
	if is_player_car:
		cam_shake_amp = maxf(cam_shake_amp, clampf(intensity * 0.55, 0.08, 0.60))
		_play_crash_sound(intensity, intensity > 0.42)

	# Vehicle-vs-vehicle momentum transfer & localized damage on the struck car too
	if not other_v.is_empty():
		var obody: CharacterBody3D = other_v["body"]
		var omass: float = other_v["mass"]
		var m_ratio := clampf(mass / maxf(400.0, mass + omass), 0.15, 0.85)
		other_v["vel_vec"] += (-world_normal) * impact_speed * m_ratio * 0.95
		if other_v["hit_cooldown"] <= 0.0:
			other_v["hit_cooldown"] = 0.22
			_apply_localized_crash_damage(other_v, world_hit, -world_normal, impact_speed * m_ratio, {})

func _repair_active_vehicle() -> void:
	if active_vehicle_idx < 0 or active_vehicle_idx >= vehicles.size():
		return
	var v: Dictionary = vehicles[active_vehicle_idx]
	for k in v["zones"].keys():
		v["zones"][k] = 0.0
	for k in v["mech"].keys():
		v["mech"][k] = 0.0
	v["pitch"] = 0.0
	v["roll"] = 0.0
	v["pitch_vel"] = 0.0
	v["roll_vel"] = 0.0
	v["ang_vel"] = 0.0
	# Restore original undeformed vertices cleanly
	var vis: Node3D = v.get("vis", null)
	if vis != null:
		_restore_mesh_recursive(vis, v["orig_meshes"])

func _restore_mesh_recursive(node: Node, orig_map: Dictionary) -> void:
	if node is MeshInstance3D:
		var mi := node as MeshInstance3D
		var mi_id := mi.get_instance_id()
		if orig_map.has(mi_id) and mi.mesh != null:
			var orig_surfs: Array = orig_map[mi_id]
			var sc := mi.mesh.get_surface_count()
			var new_mesh := ArrayMesh.new()
			for s in range(sc):
				var arrays := mi.mesh.surface_get_arrays(s)
				if arrays.is_empty():
					continue
				if s < orig_surfs.size():
					arrays[Mesh.ARRAY_VERTEX] = orig_surfs[s].duplicate()
				var mat := mi.get_active_material(s)
				new_mesh.add_surface_from_arrays(Mesh.PRIMITIVE_TRIANGLES, arrays)
				if mat != null:
					new_mesh.surface_set_material(new_mesh.get_surface_count() - 1, mat)
			if new_mesh.get_surface_count() > 0:
				mi.mesh = new_mesh
	for ch in node.get_children():
		_restore_mesh_recursive(ch, orig_map)

func _step_vehicle(delta: float) -> void:
	var v: Dictionary = vehicles[active_vehicle_idx]
	var body: CharacterBody3D = v["body"]
	var spec: Dictionary = v["spec"]
	var mech: Dictionary = v["mech"]
	var throttle := (1.0 if (gas_pressed or Input.is_key_pressed(KEY_W)) else 0.0) - (1.0 if (brake_pressed or Input.is_key_pressed(KEY_S)) else 0.0)
	var steer_in := (1.0 if (steer_left_pressed or Input.is_key_pressed(KEY_A)) else 0.0) - (1.0 if (steer_right_pressed or Input.is_key_pressed(KEY_D)) else 0.0)
	var eng_mult := maxf(0.28, 1.0 - mech["engine"] * 0.62 - mech["radiator"] * 0.20)
	var brk_mult := maxf(0.32, 1.0 - mech["brakes"] * 0.58 - mech["tyres"] * 0.18)
	var steer_mult := maxf(0.38, 1.0 - mech["steering"] * 0.52)
	var spd: float = v["speed"]
	if throttle > 0.0:
		spd = minf(spec["max_spd"] * eng_mult, spd + spec["accel"] * eng_mult * delta)
	elif throttle < 0.0:
		spd = maxf(-16.0 * eng_mult, spd - spec["accel"] * 1.45 * brk_mult * delta)
	else:
		spd = move_toward(spd, 0.0, 10.0 * delta)
	# Water buoyancy & drag in CastleRiver
	var in_water := body.position.x > 195.0 and body.position.x < 265.0 and absf(body.position.z) < 220.0
	if in_water:
		spd *= exp(-delta * 2.5)
	var eff_steer := clampf(steer_in * steer_mult + mech["steer_pull"] * (1.0 if absf(spd) > 1.5 else 0.0), -1.0, 1.0)
	if absf(spd) > 0.4:
		var turn_sign := 1.0 if spd >= 0.0 else -1.0
		body.rotation.y += eff_steer * turn_sign * 1.85 * delta * clampf(absf(spd) / 14.0, 0.25, 1.0)
	# Angular velocity from crash impulse & decay
	body.rotation.y += v["ang_vel"] * delta
	v["ang_vel"] *= exp(-delta * 3.8)
	var fwd := Vector3(sin(body.rotation.y), 0.0, cos(body.rotation.y))
	var ovel: Vector3 = v["vel_vec"]
	var grip := maxf(0.35, 1.0 - mech["tyres"] * 0.55 - mech["suspension"] * 0.25)
	if ovel.length() > 0.15:
		ovel *= exp(-delta * (3.6 * grip))
	else:
		ovel = Vector3.ZERO
	# Spawn skidmarks on hard braking / sliding
	if ((throttle < 0.0 and spd > 9.0) or (absf(eff_steer) > 0.7 and absf(spd) > 13.0) or ovel.length() > 5.0) and body.is_on_floor():
		if randf() < 0.28:
			_spawn_skidmark(body.global_position, body.rotation.y)
	# Suspension pitch/roll spring-damper on visual body
	var vis: Node3D = v.get("vis", null)
	if vis != null:
		v["pitch_vel"] += (-v["pitch"] * 45.0 - v["pitch_vel"] * 6.5 - throttle * 0.25 * (1.0 + mech["suspension"])) * delta
		v["roll_vel"] += (-v["roll"] * 42.0 - v["roll_vel"] * 6.0 - eff_steer * clampf(absf(spd) / 22.0, 0.0, 1.0) * 0.55) * delta
		v["pitch"] = clampf(v["pitch"] + v["pitch_vel"] * delta, -0.22, 0.22)
		v["roll"] = clampf(v["roll"] + v["roll_vel"] * delta, -0.25, 0.25)
		vis.rotation.x = v["pitch"]
		vis.rotation.z = v["roll"]
	body.velocity.x = fwd.x * spd + ovel.x
	body.velocity.z = fwd.z * spd + ovel.z
	body.velocity.y = (0.0 - body.position.y) * 4.0 if in_water else (body.velocity.y - 18.0 * delta)
	if body.is_on_floor() and not in_water:
		body.velocity.y = -0.5
	var pre_vel := body.velocity
	body.move_and_slide()
	if body.get_slide_collision_count() > 0:
		for c_idx in range(body.get_slide_collision_count()):
			var col := body.get_slide_collision(c_idx)
			var n := col.get_normal()
			if absf(n.y) < 0.55:
				var impact_spd := absf(pre_vel.dot(n))
				if impact_spd > 3.2 and v["hit_cooldown"] <= 0.0:
					v["hit_cooldown"] = 0.16
					var other_v: Dictionary = {}
					var collider := col.get_collider()
					for cand in vehicles:
						if cand["body"] == collider and cand != v:
							other_v = cand
							break
					_apply_localized_crash_damage(v, col.get_position(), n, impact_spd, other_v)
					ovel += n * impact_spd * 0.35
					spd *= -0.22 if pre_vel.dot(fwd) * fwd.dot(n) < 0.0 else 0.72
					break
	v["vel_vec"] = ovel
	v["speed"] = spd

func _step_player(delta: float) -> void:
	var kb := Vector2(
		(1.0 if Input.is_key_pressed(KEY_D) else 0.0) - (1.0 if Input.is_key_pressed(KEY_A) else 0.0),
		(1.0 if Input.is_key_pressed(KEY_S) else 0.0) - (1.0 if Input.is_key_pressed(KEY_W) else 0.0)
	)
	var stick := joy_vec if joy_vec.length() > 0.06 else kb
	var cam_yaw := player_body.rotation.y + cam_yaw_offset
	var fwd := Vector3(sin(cam_yaw), 0.0, cos(cam_yaw))
	var right := Vector3(-cos(cam_yaw), 0.0, sin(cam_yaw))
	# Up on joystick (stick.y < 0) ALWAYS moves forward away from camera!
	var move_dir := fwd * (-stick.y) + right * stick.x
	if move_dir.length() > 0.05:
		var dir := move_dir.normalized()
		player_body.velocity.x = dir.x * 5.8
		player_body.velocity.z = dir.z * 5.8
		var target_yaw := atan2(dir.x, dir.z)
		var diff := wrapf(target_yaw - player_body.rotation.y, -PI, PI)
		var step_turn := diff * clampf(delta * 10.0, 0.0, 1.0)
		player_body.rotation.y += step_turn
		cam_yaw_offset -= step_turn
	else:
		player_body.velocity.x = move_toward(player_body.velocity.x, 0.0, 18.0 * delta)
		player_body.velocity.z = move_toward(player_body.velocity.z, 0.0, 18.0 * delta)
	player_body.velocity.y = -0.5 if player_body.is_on_floor() else (player_body.velocity.y - 18.0 * delta)
	player_body.move_and_slide()

func _update_camera(delta: float) -> void:
	if in_vehicle:
		var v: Dictionary = vehicles[active_vehicle_idx]
		var body: CharacterBody3D = v["body"]
		var spec: Dictionary = v["spec"]
		var spd_kmh: float = absf(v["speed"]) * 3.6
		camera.fov = lerpf(camera.fov, clampf(62.0 + (spd_kmh - 40.0) * 0.06, 62.0, 74.0), delta * 4.0)
		var yaw := body.rotation.y + cam_yaw_offset
		if camera_mode == 1: # Cockpit / Hood
			var eye := body.position + Vector3(sin(body.rotation.y) * spec["len"] * 0.14, spec["h"] * 0.78, cos(body.rotation.y) * spec["len"] * 0.14)
			camera.position = eye
			camera.look_at(eye + Vector3(sin(yaw) * cos(cam_pitch), -sin(cam_pitch), cos(yaw) * cos(cam_pitch)), Vector3.UP)
		elif camera_mode == 3 and spec["is_bus"]: # Bus Passenger Seat View
			var cy := cos(body.rotation.y)
			var sy := sin(body.rotation.y)
			var lx := -0.78
			var lz := 0.55
			var seat := body.position + Vector3(lx * cy + lz * sy, spec["h"] * 0.64, -lx * sy + lz * cy)
			camera.position = seat
			camera.look_at(seat + Vector3(sin(yaw) * cos(cam_pitch), -sin(cam_pitch), cos(yaw) * cos(cam_pitch)), Vector3.UP)
		else:
			var dist := maxf(6.8, spec["len"] * (1.72 if camera_mode == 2 else 1.32))
			var height := maxf(2.5, spec["h"] * 1.42)
			var target := body.position + Vector3(0.0, spec["h"] * 0.62, 0.0)
			var desired := target + Vector3(-sin(yaw) * cos(cam_pitch) * dist, height + sin(cam_pitch) * dist * 0.45, -cos(yaw) * cos(cam_pitch) * dist)
			desired.y = maxf(desired.y, 0.9)
			camera.position = camera.position.lerp(desired, clampf(delta * 7.5, 0.0, 1.0))
			camera.look_at(target, Vector3.UP)
	else:
		var yaw := player_body.rotation.y + cam_yaw_offset
		var target := player_body.position + Vector3(0.0, 1.45, 0.0)
		var desired := target + Vector3(-sin(yaw) * cos(cam_pitch) * 4.6, 1.4 + sin(cam_pitch) * 3.0, -cos(yaw) * cos(cam_pitch) * 4.6)
		desired.y = maxf(desired.y, 0.85)
		camera.position = camera.position.lerp(desired, clampf(delta * 8.0, 0.0, 1.0))
		camera.look_at(target, Vector3.UP)

	if cam_shake_amp > 0.002:
		camera.position += Vector3(randf_range(-1.0, 1.0), randf_range(-0.6, 0.6), randf_range(-1.0, 1.0)) * cam_shake_amp * 0.35

func _update_hud() -> void:
	var v: Dictionary = vehicles[active_vehicle_idx]
	var spd_kmh: float = absf(v["speed"]) * 3.6 if in_vehicle else Vector2(player_body.velocity.x, player_body.velocity.z).length() * 3.6
	lbl_car.text = v["spec"]["name"] if in_vehicle else "Lucia (On Foot)"
	lbl_speed.text = "%d km/h" % int(round(spd_kmh))
	var hh := int(time_of_day_hours) % 24
	var mm := int((time_of_day_hours - floor(time_of_day_hours)) * 60.0)
	var wd_name: String = DAY_NAMES[(current_day - 1) % DAY_NAMES.size()]
	lbl_clock.text = "DAY %d (%s) %02d:%02d" % [current_day, wd_name, hh, mm]
	lbl_clock.modulate = Color(1.0, 0.88, 0.42) if day_banner_timer > 0.0 else Color.WHITE
	var dc := RenderingServer.get_rendering_info(RenderingServer.RENDERING_INFO_TOTAL_DRAW_CALLS_IN_FRAME)
	var prims := RenderingServer.get_rendering_info(RenderingServer.RENDERING_INFO_TOTAL_PRIMITIVES_IN_FRAME)
	lbl_stats.text = "%d FPS | DC %d | %.1fk Δ" % [Engine.get_frames_per_second(), dc, float(prims) / 1000.0]
	if lbl_damage != null:
		var zsum := 0.0
		for zv in v["zones"].values():
			zsum += float(zv)
		var dmg_pct := clampi(int(round((zsum / 13.0) * 100.0)), 0, 100)
		var mech: Dictionary = v["mech"]
		var alerts: Array = []
		if mech["engine"] > 0.25:
			alerts.append("ENG")
		if mech["steering"] > 0.25:
			alerts.append("STEER")
		if mech["brakes"] > 0.25:
			alerts.append("BRK")
		if mech["radiator"] > 0.25:
			alerts.append("RAD")
		lbl_damage.text = "DMG %d%%" % dmg_pct if alerts.is_empty() else "DMG %d%% [%s]" % [dmg_pct, ",".join(alerts)]
