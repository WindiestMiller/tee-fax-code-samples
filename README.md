# TEE-FAX code samples

TEE-FAX is my teletext-inspired golf game built in Godot. These excerpts show how it turns a three-digit input into a shot and checks whether a moving ball reaches the cup. They come from the game's GDScript source and are presented for code review.

## Translating a shot code

Source: `shot_controls.gd`. The first two digits set aim, with 50 straight ahead. The third digit selects power from a lookup table. Validation allows leading zeroes in the aim and rejects zero for power. For example, `509` aims straight at full power, while `004` aims left at 40% power.

```gdscript
const MIN_SHOT_DIGIT: int = 1
const MAX_SHOT_DIGIT: int = 9
const AIM_STEP_DEGREES: float = 0.45
const AIM_CENTRE_VALUE: int = 50
const POWER_PERCENT_BY_DIGIT: Dictionary = {
	1: 10.0,
	2: 20.0,
	3: 30.0,
	4: 40.0,
	5: 50.0,
	6: 60.0,
	7: 75.0,
	8: 85.0,
	9: 100.0,
}


static func is_shot_digit(digit_text: String) -> bool:
	return _is_decimal_digit(digit_text) and digit_text.to_int() >= MIN_SHOT_DIGIT


static func is_shot_code_valid(code: String) -> bool:
	if code.length() != 3:
		return false
	return (
		_is_decimal_digit(code.substr(0, 1))
		and _is_decimal_digit(code.substr(1, 1))
		and is_shot_digit(code.substr(2, 1))
	)


static func _is_decimal_digit(digit_text: String) -> bool:
	if digit_text.length() != 1:
		return false
	var codepoint: int = digit_text.unicode_at(0)
	return codepoint >= 48 and codepoint <= 57


static func power_percent_from_digit(digit: int) -> float:
	var safe_digit: int = clampi(digit, MIN_SHOT_DIGIT, MAX_SHOT_DIGIT)
	return float(POWER_PERCENT_BY_DIGIT.get(safe_digit, 50.0))


static func aim_degrees_from_code(code: String) -> float:
	if code.length() < 2:
		return 0.0
	var aim_value: int = clampi(code.left(2).to_int(), 0, 99)
	return float(aim_value - AIM_CENTRE_VALUE) * AIM_STEP_DEGREES
```

## Checking whether the ball reaches the cup

Source: `shot_model.gd`. A ball can cross the cup between simulation samples. The model projects the cup onto the ball's travel segment in the horizontal plane and checks the closest distance and ball speed. It also solves for the first boundary intersection when one lies on the segment, which gives the animation an entry point. The short-segment branch avoids dividing by zero when the ball barely moves.

```gdscript
const HOLE_RADIUS: float = 0.45
const HOLE_CAPTURE_SPEED: float = 4.5


static func _segment_captures_hole(start: Vector3, end: Vector3, pin: Vector3, speed: float) -> bool:
	if speed > HOLE_CAPTURE_SPEED:
		return false
	return float(_segment_hole_approach(start, end, pin)["distance"]) <= HOLE_RADIUS


static func _segment_hole_approach(start: Vector3, end: Vector3, pin: Vector3) -> Dictionary:
	var start_2d: Vector2 = Vector2(start.x, start.z)
	var end_2d: Vector2 = Vector2(end.x, end.z)
	var pin_2d: Vector2 = Vector2(pin.x, pin.z)
	var segment: Vector2 = end_2d - start_2d
	var length_squared: float = segment.length_squared()
	if length_squared <= 0.000001:
		return {
			"distance": start_2d.distance_to(pin_2d),
			"fraction": 0.0,
			"point": start,
			"entry_fraction": 0.0,
			"entry_point": start,
		}
	var nearest_fraction: float = clampf((pin_2d - start_2d).dot(segment) / length_squared, 0.0, 1.0)
	var nearest_point: Vector2 = start_2d + segment * nearest_fraction
	var entry_fraction: float = nearest_fraction
	var relative_start: Vector2 = start_2d - pin_2d
	var quadratic_b: float = 2.0 * relative_start.dot(segment)
	var quadratic_c: float = relative_start.length_squared() - HOLE_RADIUS * HOLE_RADIUS
	var discriminant: float = quadratic_b * quadratic_b - 4.0 * length_squared * quadratic_c
	if discriminant >= 0.0:
		var first_intersection: float = (
			-quadratic_b - sqrt(discriminant)
		) / (2.0 * length_squared)
		if first_intersection >= 0.0 and first_intersection <= 1.0:
			entry_fraction = first_intersection
	var entry_2d: Vector2 = start_2d + segment * entry_fraction
	return {
		"distance": nearest_point.distance_to(pin_2d),
		"fraction": nearest_fraction,
		"point": start.lerp(end, nearest_fraction),
		"entry_fraction": entry_fraction,
		"entry_point": Vector3(
			entry_2d.x,
			lerpf(start.y, end.y, entry_fraction),
			entry_2d.y
		),
	}
```


## Calculating how slope affects ball roll

In `shot_model.gd`, the ball's roll model samples terrain elevation on either side of the ball along each horizontal axis. The central differences estimate the terrain gradient. Negating the gradient gives a downhill vector. Passing elevation in as a callable lets the calculation work with different terrain surfaces.

```gdscript
static func _slope_acceleration(
	elevation_sampler: Callable,
	position: Vector3,
	gravity_factor: float
) -> Vector3:
	var sample_distance: float = 1.0
	var left: Vector3 = position + Vector3.LEFT * sample_distance
	var right: Vector3 = position + Vector3.RIGHT * sample_distance
	var negative_z: Vector3 = position + Vector3.FORWARD * sample_distance
	var positive_z: Vector3 = position + Vector3.BACK * sample_distance
	var grade_x: float = (
		_sample_elevation(elevation_sampler, right)
		- _sample_elevation(elevation_sampler, left)
	) / (2.0 * sample_distance)
	var grade_z: float = (
		_sample_elevation(elevation_sampler, positive_z)
		- _sample_elevation(elevation_sampler, negative_z)
	) / (2.0 * sample_distance)
	var downhill: Vector3 = Vector3(-grade_x, 0.0, -grade_z)
	return downhill * GRAVITY_YARDS * gravity_factor
```

## Animating a teletext page refresh

This loop from `ui/teletext_transition.gd` reveals the page colour by colour. GDScript advances the animation with timers and emits a sound cue per colour. The shader draws the reveal using the active colour, strip progress and the flags for colours already revealed.

```gdscript
	var seconds_per_line := total_seconds / float(colour_order.size() * STRIP_COUNT)
	for colour_index in colour_order:
		_refresh_material.set_shader_parameter("active_colour", colour_index)
		_refresh_material.set_shader_parameter("strip_progress", 0.0)
		sound_requested.emit("teletext_line")
		for line_index in range(STRIP_COUNT):
			_refresh_material.set_shader_parameter(
				"strip_progress", float(line_index + 1) / float(STRIP_COUNT)
			)
			await get_tree().create_timer(seconds_per_line).timeout
		revealed[colour_index] = 1.0
		_refresh_material.set_shader_parameter(
			"revealed_low", Vector4(revealed[0], revealed[1], revealed[2], revealed[3])
		)
		_refresh_material.set_shader_parameter(
			"revealed_high", Vector4(revealed[4], revealed[5], revealed[6], 0.0)
		)
```
