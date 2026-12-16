### Команда сохранения и правила форматов (ВАЖНО)

> **ЗАПРЕТ НА ZIP-ФОРМАТЫ:** НЕ генерируй и НЕ используй форматы на базе ZIP-архивов — **`.solidcraft`**, **`.sc`**, **`.3mf`** (`3mf`, `3mf-tagged`, `file.export_3mf`).
> - В CLI используй только **`.json`** (`--save <name>_gui.json` для открытия в GUI через `File -> Open`), **`.stl`** (`--out <name>.stl` для 3D-печати) или **`.step`** (`--out <name>.step` для CAD).
> - Внутри JSON-скрипта **не добавляй** `file.export` с `format: "3mf"` / `"3mf-tagged"`, `file.export_3mf`, а также `file.save` / `file.save_as` в `.sc` / `.solidcraft`. Если нужен встроенный экспорт в скрипте — используй только `format: "stl"`, `"obj"` или `"step"`.

```bash
# Сохранить проект для открытия в GUI (plain JSON, без ZIP)
solidcraft-cli run rover.json --save rover_gui.json

# Экспортировать для 3D-печати или CAD (без ZIP)
solidcraft-cli run rover.json --out rover.stl
solidcraft-cli run rover.json --out rover.step
```

### Пример скетча куба 20 20 20

{
  "commands": [
    {
      "command": "sketch.create",
      "params": {
        "plane": "XY",
        "name": "CubeSketch"
      }
    },
    {
      "command": "sketch.rectangle.two_point",
      "params": {
        "p0": [0, 0],
        "p1": [20, 20]
      }
    },
    {
      "command": "sketch.finish",
      "params": {}
    },
    {
      "command": "solid.extrude",
      "params": {
        "sketch": "CubeSketch",
        "distance": 20,
        "operation": "new",
        "body_name": "Cube"
      }
    }
  ]
}


### 1. Эскизы (`sketch.*`)
*Общие правила:* точки — `[x, y]` (числа в мм или строковые выражения над параметрами), `"id.start"` / `"id.end"`, `{at, ref}`, `"mid:<line>"`, `"on:<curve>:x,y"`, `"x:<a>+<b>:x,y"`, `{vertex:[x,y,z]}` / `{on_edge:[x,y,z]}`. Кривые создания возвращают `created: {points, curves, constraints, dimensions}`.

- **`sketch.create`**: `plane: XY | XZ | YZ | <plane_name/id> | {origin?:[x,y,z], x_dir, y_dir} | {face:[x,y,z], body?, index?, path?, fixed?:bool}`, `offset?: expr`, `flip?: bool|"x"|"y"`, `frame?: world|component`, `project_edges?: bool`, `activate_part?: bool`, `name?`
- **`sketch.edit`**: `sketch: id|name`, `restore_marker?: pos|null|false`
- **`sketch.finish`**: `restore_marker?: bool` (default true)
- **`sketch.cancel`**: `restore_marker?: bool`
- **`sketch.redefine`**: `sketch: id|name`, `plane`, `frame?`, `author_path?`
- **`sketch.replace`**: `sketch?`, `from: id|name`, `file?`
- **`sketch.options`**: `sketch?`, any of `show_profile, show_points, show_dimensions, show_constraints, show_projected, show_construction, grid, snap, slice, sketch_3d: bool`
- **`sketch.auto_project`**: `value?: bool` (toggle)
- **`sketch.inspect`**: `sketch?: id|name`
- **`sketch.solve`**: status & DOF
- **`sketch.chain`**: `curve: id` (connected chain)
- **`sketch.loose_ends`**: `sketch?` → `open`, `untied`
- **`sketch.loose_ends.tie`**: `sketch?`, `points?: [point_ids]`

**2D-примитивы и сплайны:**
- **`sketch.line`**: `points: [point...]`, `closed?: bool`, `construction?: bool`, `ids?: [..]`, `infer?: bool`, `connect?: bool`
- **`sketch.line.midpoint`**: `mid: point`, `end: [x,y]`, `construction?: bool`
- **`sketch.draw.dimensioned`**: `command: sketch.*`, `params: obj`, `dimensions: {role: val|"name=expr"}`, `as_drawn?: bool`, `locate?: bool`
- **`sketch.rectangle.two_point`**: `p0, p1: [x,y]`, `construction?`, `connect?` → `sides {bottom,right,top,left}`, `corners`
- **`sketch.rectangle.three_point`**: `p0, p1` (1st edge), `p2` (opp edge), `construction?`, `connect?`
- **`sketch.rectangle.rounded`**: `p0, p1: [x,y]`, `radius: expr`, `construction?`, `connect?` → `sides`, `arcs`, `diagonal`, `centre`
- **`sketch.rectangle.center`**: `center, corner: [x,y]`, `construction?`, `connect?`
- **`sketch.circle.center`**: `center: point`, `radius | diameter: number|expr`, `through?: point_ref`, `construction?`, `connect?`
- **`sketch.circle.two_point`**: `p0, p1` (diameter ends), `construction?`, `connect?`
- **`sketch.circle.three_point`**: `p0, p1, p2: point`, `construction?`, `connect?`
- **`sketch.circle.two_tangent`**: `curves: [2]`, `radius | diameter: expr`, `near: [x,y]`
- **`sketch.circle.three_tangent`**: `curves: [3]`, `near: [x,y]`
- **`sketch.arc.three_point`**: `start, end, through: point`, `construction?`, `connect?`
- **`sketch.arc.center_point`**: `center, start, end (clockwise?: bool) | sweep: deg`, `construction?`, `connect?`
- **`sketch.arc.tangent`**: `start: "curve.end"`, `end: point`, `curve?`
- **`sketch.polygon.inscribed`**: `center, radius, sides, angle?: deg`, `connect?`
- **`sketch.polygon.circumscribed`**: `center, radius, sides, angle?: deg`, `connect?`
- **`sketch.polygon.edge`**: `p0, p1, sides`, `connect?`
- **`sketch.slot.center_to_center`**: `p0, p1` (arc centres), `width: number|expr`, `connect?` → `centre_line, middle`
- **`sketch.slot.overall`**: `p0, p1` (overall ends), `width: number|expr`, `connect?`
- **`sketch.slot.center_point`**: `center, end, width: number|expr`
- **`sketch.slot.arc_three_point`**: `start, through, end, width: number|expr`
- **`sketch.slot.arc_center`**: `center, start, end | sweep: deg, width: number|expr`
- **`sketch.ellipse`**: `center, major: [x,y], minor: [x,y] | minor_radius: number|expr`, `axes?: bool` (default true)
- **`sketch.spline.fit_point`**: `points: [point...]`, `periodic?: bool`
- **`sketch.spline.control_point`**: `points: [point...]` (cubic)
- **`sketch.spline.control_point_5`**: `points: [point...]` (degree 5)
- **`sketch.spline.insert_point`**: `curve: id`, `at: [x,y]`, `end?: start|end`
- **`sketch.spline.remove_point`**: `curve: id`, `point: id|"s.start"|"s.end"`
- **`sketch.spline.handles`**: `curve: id`
- **`sketch.spline.reset_handles`**: `curve: id`
- **`sketch.spline.reverse`**: `curve: id`
- **`sketch.conic`**: `start, end, apex: point`, `rho?: 0..1` (default 0.5)
- **`sketch.blend_curve`**: `a, b: curve_ends`, `continuity?: g1|g2|g3|g4`
- **`sketch.equation_curve`**: `x: "x(t)", y: "y(t)"` (or `explicit: true, y: "f(x)"`), `start, end`, `tolerance?: mm`, `construction?: bool`, `variable_unit?: "number"|"range"`
- **`sketch.equation_curve.edit`**: `curve: id`, `x?, y?, explicit?, start?, end?, tolerance?, variable_unit?`
- **`sketch.point`**: `point: point|snap|{vertex}|{on_edge}`, `id?`, `connect?`
- **`sketch.point.divide`**: `curve: id | curves: [ids]`, `segments: 2..500`
- **`sketch.text`**: `text | text_expression`, `at: [x,y]`, `height?: expr`, `angle?: deg`, `font?`, `bold?`, `italic?`, `align?: left|center|right`, `vertical_align?: baseline|top|middle|bottom`, `letter_spacing?`, `line_spacing?`, `path?: curve_id`, `reverse?: bool`
- **`sketch.edit_text`**: `link | entity`, `text? | text_expression?`, `at?`, `height?`, `angle?`, `font?`, `bold?`, `italic?`, `align?`, `vertical_align?`, `letter_spacing?`, `line_spacing?`, `path?`, `reverse?`, `edits?`
- **`sketch.construction_line`** (+ `.horizontal`, `.vertical`, `.angle`, `.parallel`, `.perpendicular`, `.tangent_external`, `.tangent_at`, `.tangent_two`, `.bisector`): `at: point`, `through?`, `curve?`, `curve2?`, `angle?: deg`, `offset?`, `near?`, `solution?`, `length?`, `construction?: false`

**3D-эскиз (требует `sketch.options` с `sketch_3d: true`):**
- **`sketch.line3d`**: `points: [[x,y,z]...]`
- **`sketch.spline3d`**: `points: [[x,y,z]...]`
- **`sketch.arc3d`**: `start, through, end: [x,y,z]`
- **`sketch.point3d`**: `point: [x,y,z]`
- **`sketch.move3d`**: `wire: id, index? | point`, `to: [x,y,z] | by: [dx,dy,dz]`

**Размеры и ограничения:**
- **`sketch.dimension`**: `entities: [refs | "mid:line_id" | {edge:[x,y,z],body?} | {vertex:[x,y,z],body?}]`, `type?: auto|distance|horizontal|distance_x|vertical|distance_y|length|radius|diameter|major|minor|angle|arc_length`, `value?: num|expr|"name=expr"`, `text_at?: [x,y]`, `if_redundant?: "driven"`, `half_axes?: bool`, `scale_sketch?: bool`, `scale_about_origin?: bool`
- **`sketch.toggle_driven`**: `constraint: dim_id`, `driven?: bool`
- **`sketch.toggle_diameter`**: `constraint: dim_id`, `diameter?: bool`, `sketch?`
- **`sketch.constraint.horizontal_vertical`**: `line: id | points: [a,b]`, `mode?: horizontal|vertical`
- **`sketch.constraint.coincident`**: `a, b: point|curve|"x"|"y"|{midpoint:line}|{edge}|{vertex}`
- **`sketch.constraint.tangent`**: `a, b: curves|"x"|"y"|endpoint|{edge}|{vertex}`
- **`sketch.constraint.equal`**: `a, b | curves: [2..200]`
- **`sketch.constraint.parallel`**: `a, b: lines|"x"|"y"|{edge}`
- **`sketch.constraint.perpendicular`**: `a, b: lines|"x"|"y"|{edge}`
- **`sketch.constraint.fix`**: `entity | entities: [...]`, `fixed?: bool`
- **`sketch.constraint.midpoint`**: `point, line | a, b`
- **`sketch.constraint.concentric`**: `a, b: circle/arc/point`
- **`sketch.constraint.collinear`**: `a, b: lines|"x"|"y"|{edge}`
- **`sketch.constraint.symmetry`**: `a, b`, `line: id|"x"|"y"|point_id`
- **`sketch.constraint.curvature`**: `a, b` (G2)
- **`sketch.constraint.polygon`**: `lines: [ids]`
- **`sketch.auto_constrain`**: `tolerance?`, `angle_tolerance?`, `dimensions?: bool`
- **`sketch.auto_constrain_from_datum`**: `datum?: point_ref`
- **`sketch.finish_auto_constrain`**: auto_constrain + finish
- **`sketch.constrainer`**: `entities: [1..2 ids]`

**Редактирование и проекции эскиза:**
- **`sketch.construction`**: `curves: [ids]`, `value?: bool`
- **`sketch.centerline`**: `curves: [line_ids]`, `value?: bool`
- **`sketch.infinite`**: `curves: [line_ids]`, `value?: bool`
- **`sketch.delete`**: `entities: [ids]`
- **`sketch.move_point`**: `point: ref`, `to: [x,y]`
- **`sketch.move_points`**: `moves: [{point:ref|near:[x,y], to:[x,y]}]`, `tolerance?`, `sketch?`
- **`sketch.fillet`**: `point | points | a, b`, `radius: expr`
- **`sketch.chamfer.equal_distance`**: `point | points | a, b`, `distance`
- **`sketch.chamfer.distance_angle`**: `point | points | a, b`, `distance, angle: deg`
- **`sketch.chamfer.two_distance`**: `point | points | a, b`, `distance, distance2`
- **`sketch.offset`**: `curves: [ids]`, `distance: expr`, `side?: [x,y]`, `chain?: bool`, `direction?: one_side|symmetric`, `symmetric?: bool`, `distance2?: expr`, `flip?: bool`, `instances?: 1..100`
- **`sketch.offset.break`**: `curve: id`
- **`sketch.trim`**: `curve: id`, `at: [x,y]`
- **`sketch.trim.path`**: `points: [[x,y]...]`, `dry_run?: bool`
- **`sketch.extend`**: `curve: id, at: [x,y] | curves: [id,id], at?`
- **`sketch.break`**: `curve: id`, `at: [x,y] | points: [[x,y]...]`
- **`sketch.scale`**: `entities: [ids]`, `base: point`, `factor: number`
- **`sketch.transform`**: `entities: [ids]`, `factor?`, `angle?: deg`, `center?: point`, `translate?: [dx,dy]`
- **`sketch.move`**: `entities: [ids]`, `translate?: [dx,dy]`, `angle?: deg`, `center?: [x,y]`, `copy?: bool`, `rotate_constraints?: bool`
- **`sketch.mirror`**: `entities: [ids]`, `line: id|"x"|"y"|{axis:X|Y|Z}`
- **`sketch.pattern.circular`**: `entities: [ids]`, `center: point`, `count: 2..500`, `angle?: deg`, `alignment?: left|center|right`, `reversed?: bool`, `pattern?`
- **`sketch.pattern.rectangular`**: `entities: [ids]`, `count, spacing, count2?, spacing2?`, `direction?, direction2?`, `dir?, dir2?`, `alignment?, alignment2?`, `reversed?, reversed2?`, `pattern?`
- **`sketch.project`**: `refs: [{edge,body?}|{face,body?}|{body}|{vertex,body?}|{sketch,curve/point}|{point:name}|"origin"|{axis}|{plane}]`, `projection_link?: bool`, `construction?: bool`
- **`sketch.intersect`**: `refs: [{body}|{face}|{edge}|{sketch,curve}]`, `projection_link?: bool`, `construction?: bool`
- **`sketch.include_3d`**: `refs`, `construction?: bool`
- **`sketch.project_to_surface`**: `curves: [{sketch,curve}...]`, `face: [x,y,z]`, `body?`
- **`sketch.intersection_curve`**: `a, b: {body}|{face}|{sketch,curve}`
- **`sketch.spun_profile`**: `body: name`, `axis: curve_id|X|Y|Z`
- **`sketch.isoparametric_curve`**: `face: [x,y,z]`, `body?`, `direction?: u|v|[x,y,z]`
- **`sketch.fit_curves_to_section`**: `body: name`
- **`sketch.break_link`**: `link? | entities?`
- **`sketch.insert_dxf`**: `path | text`, `at?`, `scale?|width?|height?`, `angle?`, `align?: "origin"|"center"`, `tolerance?`, `fixed?`, `plane?`
- **`sketch.insert_svg`**: `path | text`, `at?`, `scale?|width?|height?`, `size_from?: "geometry"|"viewbox"`, `angle?`, `align?: "origin"|"center"`, `tolerance?`, `fixed?`, `plane?`
- **`sketch.insert_airfoil`**: `path | text`, `format?: "selig"|"lednicer"`, `chord`, `pivot?`, `at?`, `angle?`, `flip?`, `tolerance?`, `plane?`, `name?`

---

### 2. Твёрдотельное моделирование (`solid.*`, `face.*`, `body.*`, `mesh.*`)
- **`solid.extrude`**: `distance: expr | through_all: true`, `taper?: angle`, `corner?: preserve_curvature|tangent|round`, `sketch?`, `profiles?: all|[idx]|[{curves:[ids]}]|[{point:[x,y]}]`, `exact_regions?: bool`, `face?: [x,y,z]`, `faces?: [[x,y,z]...]`, `face_body?`, `fixed?: true`, `direction?: positive|negative|symmetric`, `convention?: total_distance|legacy_per_side`, `distance2?: expr`, `start_offset?: expr`, `to?: [x,y,z]`, `to_offset?: expr`, `from?: [x,y,z]`, `operation?: new|join|cut|intersect|auto`, `touching?: separate|one_body`, `targets?: [body]`, `name?`, `body_name?`, `thin?: true`, `curves?`, `thickness?: expr`, `side?: center|inside|outside|two_sides`, `thickness2?: expr`
- **`solid.revolve`**: `axis: sketch_line_id|x|y|X|Y|Z|{type:world,axis}|{sketch,curve}|axis_name|{origin,dir}|{edge|face:[x,y,z]}`, `angle?: expr` (default 360 deg), `angle2?: expr`, `direction?: symmetric`, `convention?: sketch_normal|legacy_axis_start`, `to?: [x,y,z]`, `sketch?, profiles? | face, face_body?, fixed?`, `operation?, touching?, targets?, name?, body_name?`
- **`solid.sweep`**: `sketch`, `profiles?`, `path_sketch`, `path: [curve_ids] | path_body?, path_edges?: [[x,y,z]...]`, `orientation?: perpendicular|parallel|[x,y,z]`, `twist?: angle`, `scale?: expr`, `rails?: [{sketch?, curves:[ids]}]`, `rail_fit?: scale|stretch`, `operation?, touching?, targets?, name?, body_name?`
- **`solid.loft`**: `sections: [{sketch, profiles?}|{sketch, point:id}]` (2..50), `rails?: [{sketch, curves:[ids]}]`, `rail_fit?: scale|stretch`, `operation?, touching?, targets?, name?, body_name?`
- **`solid.box`**: `length, width, height: expr`, `corner?: [x,y,z] | center?: [x,y,z]`, `operation?, touching?, targets?, name?, body_name?`
- **`solid.cylinder`**: `radius | diameter, height: expr`, `base?: [x,y,z]`, `axis?: X|Y|Z|[x,y,z]`, `references?: [{edge:[x,y,z], distance:expr}]`, `operation?, touching?, targets?, name?, body_name?`
- **`solid.sphere`**: `radius | diameter: expr`, `center?: [x,y,z]`, `operation?, touching?, targets?, name?, body_name?`
- **`solid.torus`**: `major, minor: expr`, `center?: [x,y,z]`, `operation?, touching?, targets?, name?, body_name?`
- **`solid.cone`**: `radius | diameter, height: expr`, `top_radius? | top_diameter?`, `base?: [x,y,z]`, `axis?: X|Y|Z|[x,y,z]`, `operation?, touching?, targets?, name?, body_name?`
- **`solid.coil`**: `diameter`, 2 of `revolutions (turns), height, pitch`, `section_size`, `section?: circular|square`, `section_position?: inside|center|outside`, `base?`, `axis?`, `start_angle?`, `clockwise?`, `sketch?, profiles?`, `operation?, targets?, name?, body_name?`
- **`solid.pipe`**: `path_sketch`, `path: [curve_ids]`, `diameter: expr`, `wall?: expr`, `operation?, targets?, name?, body_name?`
- **`solid.bounding_solid`**: `bodies?: [names]`, `margin?: expr`, `name?, body_name?`
- **`solid.hole`**: `position: [x,y,z] | sketch + points?`, `flip?`, `single?`, `direction?`, `diameter | thread | clearance ("M6", fit?: close|normal|loose)`, `head?: "ISO 4762"|"ISO 7380-1"`, `head_gap?`, `depth? | to?: [x,y,z]`, `references?: [{edge,distance}]`, `type?: simple|drilled|counterbore|countersink`, `tip_angle?`, `cb_diameter?, cb_depth?, bridge?`, `cs_diameter?, cs_angle?`, `hand?: right|left`, `thread_class?, thread_depth?, modeled?: bool, ease_out?: expr|standard|short`, `targets?: [body]`
- **`solid.thread`**: `face: [x,y,z] | faces: [{body, point:[x,y,z]}]`, `single_face_selection?`, `form?: metric|trapezoidal|acme|buttress|buttress_asme|bspp|rp|bspt|npt`, `designation?: str`, `hand?: right|left|both`, `steep_flank?: start|end`, `starts?: 1..8`, `ease_out?`, `tip?: none|start|both`, `chamfer_angle?, chamfer_depth?`, `extent?: full|length|up_to`, `length?`, `up_to?`, `from?`, `modeled?: bool`, `continuous_flanks?: bool`
- **`solid.fillet`**: `edges: [[x,y,z]|{body,index}]`, `radius: expr`, `tangent_chain?: bool`, `body?`, `type?: constant|curvature|chord|variable|spline`, `radius2?, start?, radii?, knots?, mid?, smooth?`, `corner?: rolling|g2`, `setbacks?: [{vertex,distance}]`, `turn?: mitre|swept`, `fit?: exact|reduce|taper`
- **`solid.chamfer`**: `edges: [[x,y,z]|{body,index}]`, `distance: expr`, `tangent_chain?: bool`, `distance2? | angle?`, `flip?: bool`, `body?`
- **`solid.shell`**: `faces: [[x,y,z]|face_name]` (empty for closed hollow), `thickness: expr`, `direction?: inside|outside|both`, `tangent_chain?: bool`, `body?`
- **`solid.draft`**: `faces: [[x,y,z]|face_name]`, `angle: expr`, `neutral: XY|XZ|YZ|plane|{origin,normal}`, `pull?: [x,y,z]`, `body?`
- **`solid.combine`**: `target: body`, `tools: [body]`, `operation?: join|cut|intersect`, `touching?: separate|one_body`, `keep_tools?: bool`, `new_component?: bool`, `component_name?`
- **`solid.split_face`**: `faces`, `body?`, and `plane | tool:{body,point} | sketch (loops?:bool)`
- **`solid.split_body`**: `body: name`, `plane | tool:{body,point} | sketch + line`
- **`solid.press_pull`**: `face: [x,y,z] | edges: [[x,y,z]...]`, `distance: expr`, `body?`
- **`solid.offset_face`**: `faces: [[x,y,z]|face_name]`, `distance: expr`, `body?`
- **`solid.replace_face`**: `faces`, `target: plane | target_face: [x,y,z]`, `body?`
- **`face.delete`**: `faces: [[x,y,z]|face_name]`, `body?`, `heal?: bool` (default true)
- **`solid.boundary_fill`**: `tools: [bodies]`, `cells: [[x,y,z]...]`, `operation?: new|join|cut|intersect`, `remove_tools?: bool`
- **`solid.rib`**: `sketch, curves: [open_curve_ids]`, `thickness`, `depth?`, `flip?`, `direction?: in_plane|normal`
- **`solid.web`**: `sketch, curves: [open_curve_ids]`, `thickness`, `depth?`, `flip?`, `direction?: in_plane|normal`
- **`solid.emboss`**: `sketch, profiles?`, `depth`, `mode?: emboss|deboss`, `targets?`, `face?: [x,y,z]`
- **`solid.cell_grid`**: `size, web, depth: expr | through_all: true`, `shape?: hexagon|square|triangle|circle|polygon`, `sides?`, `dot_grid?: hexagonal|square`, `angle?`, `anchor?`, `clip?: whole|snap|free`, `keepout_clip?`, `snap_inset?`, `margin?`, `direction?`, `sketch?`, `profiles?`, `targets?`, `name?`
- **`solid.pattern.rectangular`**: `features | bodies | components: [names]`, `dir1: [x,y,z]`, `count1, spacing1`, `dir2?, count2?, spacing2?`, `alignment?, alignment2?`, `reversed?, reversed2?`
- **`solid.pattern.circular`**: `features | bodies | components: [names]`, `axis: X|Y|Z|axis_name|{origin,dir}|{edge|face:[x,y,z]}`, `count`, `angle?`, `alignment?`, `reversed?`
- **`solid.pattern.path`**: `features | bodies | components: [names]`, `path_sketch`, `path: [curve_ids]`, `count`, `spacing | distance`, `orientation?: identical|path`, `flip?`
- **`solid.mirror`**: `features | bodies | components: [names]`, `combine?: bool`, `plane: XY|XZ|YZ|plane|{origin,normal}|{origin,x_dir,y_dir}`
- **`solid.scale`**: `bodies: [names]`, `factor: expr | factors: [x,y,z]`, `origin?: [x,y,z]`
- **`solid.move`**: `bodies: [names]`, `translate?: [x,y,z]`, `axis?: [x,y,z]`, `angle?: angle`, `origin?: [x,y,z]`, `matrix?: 3x4|4x4`, `copy?: bool`, `occurrences?`, `name?, body_name?, body_names?`
- **`solid.align`**: `bodies: [names]`, `from | from_face | from_plane | from_frame`, `to | to_face | to_plane | to_frame`, `flip?`, `axes?: [x,y,z]`, `angle?`
- **`solid.remove`**: `bodies: [names]`
- **`body.rename`**: `body | bodies`, `name`
- **`body.repair`**: `body: name`, `gap?: expr`, `patch_holes?: bool`, `name?`
- **`body.print_face`**: `body: name`, `point?: [x,y,z]` (omit to clear)
- **`mesh.convert`**: `body?: mesh_name`, `tolerance?: expr`, `name?`

---

### 3. Поверхности (`surface.*`)
- **`surface.extrude`**: `sketch?, curves? and/or profiles?`, `distance: expr`, `direction?: positive|negative|symmetric`, `convention?`, `distance2?`, `start_offset?`, `name?, body_name?`
- **`surface.revolve`**: `sketch?, curves? and/or profiles?`, `axis`, `angle?`, `angle2?`, `symmetric?`, `name?, body_name?`
- **`surface.sweep`**: `sketch?, curves? and/or profiles?`, `path_sketch`, `path | path_body?, path_edges?`, `orientation?, twist?, scale?, rails?, rail_fit?`, `name?, body_name?`
- **`surface.loft`**: `sections: [{sketch, curves?, profiles?}|{body, edges}]`, `continuity?: [g0..g3, g0..g3]`, `crown?: [num, num]`, `rails?, rail_fit?`, `name?, body_name?`
- **`surface.patch`**: `sketch?, profiles? | profiles_3d: [idx] | edges: [[x,y,z]...], body?`, `continuity?: g0..g4 | [{edge,g}]`, `points?: [[x,y,z]...]`, `crown?: -0.9..3`, `name?, body_name?`
- **`surface.boundary`**: (`sketch?, curves: [2..4]`, `continuity?`, `crown?`, `samples?`) OR (`u: [curve...], v?: [curve...]`, each `"id"|{sketch?,curves}|{body,edges,continuity?}|{point:[x,y,z]}`), `operation?: new|join`, `name?, body_name?`
- **`surface.offset`**: `faces: [[x,y,z]...]`, `body?`, `distance: expr`, `chain?: bool`, `tolerance?: expr`
- **`surface.ruled`**: `body, edges: [[x,y,z]...]`, `distance: expr`, `mode?: normal|tangent|angle|direction`, `angle?`, `direction?`, `face?`, `flip?`, `corners?: mitre|round`, `far?`
- **`surface.blend`**: `from, to: {body, edges:[[x,y,z]...]}`, `continuity?`, `bulge?`, `align?`, `seam?`, `stitch?: bool`, `name?, body_name?`
- **`surface.stitch`**: `bodies: [names]`, `tolerance?: expr`
- **`surface.unstitch`**: `body`, `faces?: [[x,y,z]...]`
- **`surface.thicken`**: `bodies: [surface_names]`, `thickness: expr`, `symmetric?: bool`, `operation?: new|join|cut|intersect`, `targets?`
- **`surface.extend`**: `body`, `edges: [[x,y,z]...]`, `distance` (or `up_to: plane|{body,point}|"bounds"`), `mode?: natural|tangent|curvature`, `neighbours?: bool`
- **`surface.trim`**: `body`, `plane | tool:{body,point} | curves:{sketch,curves?,direction?}`, `keep: [x,y,z]|[[x,y,z]...]` (or mutual trim: `with`, `keep_with`, `extend?`, `stitch?`)
- **`surface.untrim`**: `face: {body,point}`, `holes?: all|[[x,y,z]...]`, `outer?: bool`, `in_place?: bool`
- **`surface.reverse_normal`**: `body`, `faces?: [[x,y,z]...]`
- **`surface.fair`**: `body`, `faces?`, `strength?: 0..1`, `iterations?: 1..1000`, `keep_edges?: bool`, `tolerance?`, `name?`
- **`surface.match`**: `body`, `faces?`, `target: body`, `edges: [[x,y,z]...]`, `order?: g1|g2|g3`

---

### 4. Вспомогательная геометрия (`construct.*`)
- **`construct.plane`** / **`construct.axis`** / **`construct.point`**: `refs: [1..3 refs]`, `with?: {offset, angle, t, name...}` (автовыбор метода)
- **`construct.plane.offset`**: `base: XY|XZ|YZ|plane|{face,body?,index?,path?}`, `offset: expr | through: point_ref`, `name?`
- **`construct.plane.at_angle`**: `base`, `axis`, `angle: expr`, `direction_only?`, `pivot?`, `name?`
- **`construct.plane.midplane`**: `a, b: plane|planar_face`, `name?`
- **`construct.plane.two_edges`**: `a, b: straight_edge|line`, `name?`
- **`construct.plane.axis_point`**: `axis`, `point`, `name?`
- **`construct.plane.three_points`**: `a, b, c: point_ref`, `name?`
- **`construct.plane.tangent`**: `face: ref`, `at?: [x,y,z]`, `reference?: plane|face`, `angle?: expr`, `name?`
- **`construct.plane.along_path`**: `path: edge|curve`, `t: 0..1` (default 0.5), `name?`
- **`construct.plane.perpendicular`**: `plane`, `line`, `name?`
- **`construct.axis.through_cylinder`**: `face: cyl/cone/torus/circle_edge`, `name?`
- **`construct.axis.normal_to_face`**: `face`, `point`, `name?`
- **`construct.axis.two_planes`**: `a, b: plane|face`, `name?`
- **`construct.axis.two_points`**: `a, b: point_ref`, `name?`
- **`construct.axis.edge`**: `edge: straight_edge|line`, `name?`
- **`construct.point.vertex`**: `point`, `name?`
- **`construct.point.two_edges`**: `a, b`, `name?`
- **`construct.point.three_planes`**: `a, b, c`, `name?`
- **`construct.point.center`**: `of: circle/arc/sphere/torus`, `name?`
- **`construct.point.edge_plane`**: `edge`, `plane`, `name?`
- **`construct.point.along_path`**: `path`, `t: 0..1`, `name?`

---

### 5. Листовой металл (`sheet.*`), пластик (`plastic.*`), фермы/рамы (`frame.*`)
- **`sheet.flange`**: `base` (`sketch, profiles?, rule?, flip?`) | `contour` (`sketch, curves, distance, rule?, flip?, reverse?`) | `edge` (`edges, height, angle?, radius?, height_from?: outer|inner|tangent, position?: inside|outside|middle|material_outside|tangent, flip?, body?, corner_relief_shape?, corner_relief?, then?`), `type?: base|edge|contour`, `name?, body_name?`
- **`sheet.path_flange`**: `edge: [x,y,z]`, `sketch + curves`, `radius?`, `body?`
- **`sheet.perforate`**: `diameter, pitch: expr`, `margin?`, `pattern?: staggered|square`, `body?`, `sketch? + profiles?`
- **`sheet.hem`**: `edges: [[x,y,z]...]`, `length`, `gap?`, `flip?`, `body?`
- **`sheet.fold`**: `line: sketch+curve | points: [[x,y,z],[x,y,z]]`, `angle?`, `radius?`, `position?: centerline|start|end|mould`, `fixed?: [x,y,z]`, `flip?`, `body?`
- **`sheet.unfold`**: `body?`
- **`sheet.refold`**: `body?`
- **`sheet.convert`**: `body, face: [x,y,z]|face_name`, `rule?`, `bends?: [[x,y,z]...]`
- **`sheet.manage_rules`**: `name`, `thickness?, k_factor?, bend_radius?, relief_width?, relief_depth?, corner_relief?, hem_gap?, gap?, corner_relief_shape?: notch|round|rectangular|tear, angle_display?: bend|included, active?: bool, delete?: bool`
- **`sheet.rules`**: список правил
- **`sheet.flat_pattern`**: `body?` → контуры, вырезы, линии и таблица сгибов
- **`sheet.export_dxf`**: `body?, path?, curves?: exact|arcs, text?: cut|etch, bend_notes?, note_height?, bend_lines?, layers?: roles|single, per_body?`
- **`sheet.export_bend_table`**: `body?, format?: csv|json, path?`
- **`plastic.boss`**: `position: [x,y,z]`, `direction?`, `diameter, height`, `hole_diameter?, hole_depth?`, `draft?, fillet?`, `ribs?, rib_thickness?, rib_length?, rib_offset?`, `body?`
- **`plastic.lip`**: `face: [x,y,z]`, `width, height`, `type?: lip|groove`, `gap?`, `side?: inside|outside`, `body?`
- **`plastic.snap_fit`**: `position, direction?, hook: [x,y,z], length, thickness, width, catch_depth, catch_length`, `base_height?`, `new_body?`, `body?`
- **`plastic.rest`**: `position, direction?, width, length?, along?, height, draft?, thickness?, body?`
- **`plastic.manage_rules` / `plastic.assign_rule` / `plastic.rules`**
- **`frame.member`**: `sketch`, `lines?: [curve_ids]`, `profile: {kind: bar|round_bar|rect_tube|round_tube|angle|channel|i_beam, ...dims} | {size: str} | profile_sketch`, `anchor?`, `locate?: [x,y]`, `angle?`, `mirror?`, `name?, body_name?, names?`
- **`frame.profile.list`**: `family?: RSC|PFC|RSA|SHS|RHS|CHS`
- **`frame.profile.properties`**: `profile`, `density?`
- **`frame.profile.insert`**: `profile`, `at?, anchor?, angle?, fixed?, sketch?`
- **`frame.end_cap`**: `faces: [{face, body, index, path?}]`, `thickness`, `offset? | ratio?`, `chamfer?`, `direction?: outward|inward`, `name?, body_names?`

---

### 6. Сборки, компоненты, сопряжения и крепеж
- **`component.create`**: `name?`, `parent?`, `parent_path?`, `activate?: bool`, `grounded?: bool`
- **`component.from_bodies`**: `bodies: [names]`
- **`component.activate`**: `component: id|name|0|"root"`, `occurrence?, path?`
- **`component.list`**: `compact?: bool`, `bodies?: bool`
- **`component.rename`** / **`component.delete`** / **`component.unlock`**: `component`, (`name?`)
- **`component.move_bodies`** / **`component.copy_bodies`**: `bodies: [names]`, `component?`, `component_path?`, `from_path?`
- **`component.move_sketches`** / **`component.move_sketches.to_parts`** / **`component.move_features`**
- **`component.capture_position`** / **`component.revert_position`** (`occurrences?`)
- **`component.insert_design`**: `path: .json` *(не использовать ZIP `.sc`)*, `configuration?`, `name?`, `parent?`, `translate?: [x,y,z]`, `reuse?: bool`
- **`component.update_links`** / **`component.relink`** / **`component.break_link`** / **`component.extract`** / **`component.replace_with_link`** / **`component.links`** / **`component.paste_new`** / **`component.paste_from_design`**
- **`component.properties`** / **`occurrence.properties`**: физические свойства (масса, объём, ЦМ, инерция)
- **`occurrence.copy`**: `component|occurrence`, `path?`, `parent?`, `translate?`, `in_place?`, `parent_path?`
- **`occurrence.move`**: `occurrence, path?`, `space?: local|world`, `translate?`, `axis?, angle?, origin?`, `to? | to_matrix? | matrix?`, `tolerance?`, `capture?: bool`, `move_grounded?: bool`
- **`occurrence.align`**: `occurrence?|occurrences?|path?|paths?`, `from|from_face|from_plane`, `to|to_face|to_plane`, `flip?`, `capture?`, `move_grounded?`
- **`occurrence.ground`**: `occurrence`, `grounded?: bool`
- **`occurrence.reparent`**: `occurrence, path?, parent, parent_path?`
- **`joint.origin`**: `name?, occurrence?, path?`, `face | circle | edge | point | plane | axis`, `on?, corner?, z?, x?, body?, end?`
- **`joint.create`**: `type: rigid|revolute|slider|cylindrical|pin_slot|planar|ball | parallel|perpendicular|angle|point_on_plane|point_on_line|line_on_plane`, `a, b: joint_origins|name`, `values?`, `limits?`, `flip?`, `offset?`, `angle?`, `name?, quiet?`
- **`joint.as_built`**: `type, a, b: occurrence`, `at?: joint_origin`, `name?, limits?, quiet?`
- **`joint.rigid_group`**: `occurrences: [ids|names]`
- **`joint.drive`**: `joint`, `value | values`, `index?`, `quiet?, stop_at_budget?`
- **`joint.reach`**: `occurrence, point: [x,y,z]`, `at?, z?, axis?, joints?, quiet?`
- **`joint.motion_link`**: `a, b: joints, ratio, offset?, ia?, ib?, link?`
- **`joint.gear`**: `a, b, ra, rb, internal?, reverse?, link?`
- **`joint.rack_pinion`**: `a, b, radius, reverse?, link?`
- **`joint.screw`**: `joint | a, b`, `pitch, reverse?, link?`
- **`joint.cam`**: `a, b, profile, follower?, radius?, tip?, flip?, link?`
- **`joint.limits`** / **`joint.edit`** / **`joint.delete`** / **`joint.list`** / **`joint.inspect`** / **`joint.solve`** / **`joint.sweep`** / **`joint.find_limits`**
- **`assembly.constraint.create`**: `type: mate|flush|distance|concentric|insert|parallel|perpendicular|angle|tangent|point_on_axis`, `a, b`, `offset?, angle?, flip?, name?, quiet?`
- **`assembly.constraint.edit`**: `constraint`, `type?, offset?, angle?, flip?, name?, suppressed?, quiet?`
- **`assembly.mass_properties`** / **`assembly.bom`**
- **`contact.enable_sets`** / **`enable_all`** / **`disable_all`** / **`create`** / **`edit`** / **`list`** / **`check`**
- **`motion.study`** / **`motion.play`** / **`motion.trace`** / **`motion.trace.keep`** (сохраняет траекторию как 3D-сплайн) / **`motion.interference`**
- **`parts.library`**: `family?` (справочник стандартного крепежа/подшипников)
- **`parts.insert`** / **`parts.fastener`**: `family, size, length?, at?: [x,y,z]|[points] | point?, direction?, flip?, name?`
- **`parts.resize`**: `component, size?, length?`

---

### 7. Параметры, конфигурации, история (Timeline), проверки и файлы
- **`parameters.add`**: `name, expression, unit?: mm|cm|m|in|ft|deg|rad|""|text`, `comment?, favorite?`
- **`parameters.change`**: `name, expression, unit?, comment?, new_name?` | `delete: name` | `changes: {name: expr}`
- **`parameters.rename`** / **`parameters.delete`** / **`parameters.list`** (`filter?`) / **`parameters.users`** / **`parameters.graph`**
- **`expr.evaluate`**: `expression, kind?: length|angle|unitless`
- **`config.configure`** / **`config.table`** / **`config.column`** / **`config.row`** / **`config.activate`** / **`config.preview`** / **`config.rule`** / **`config.rules`**
- **`timeline.compute_all`**
- **`timeline.inspect`**: `group? | feature: id|name` (показывает `definition` и `inputs` для `timeline.edit`)
- **`timeline.edit`**: `feature: id|name, set: {...}`
- **`timeline.redefine`**: `feature, command, params`
- **`timeline.delete`** / **`timeline.rename`** / **`timeline.suppress`** / **`timeline.rollback`** / **`timeline.roll_to`** / **`timeline.reorder`** / **`timeline.reorder_many`** / **`timeline.dependents`** / **`timeline.copy`** / **`timeline.paste`** / **`timeline.add`**
- **`model.faces`**: `body: name` → `index, name, exact, area, centroid, plane_normal, point, cylinder?, sheet_face?`
- **`model.edges`**: `body: name`
- **`model.threads`** / **`model.body_features`** / **`model.mesh`** (`body, tolerance?`)
- **`inspect.measure`**: `bodies?: [names], names_only?` | `items: [1..2 selections]` → объёмы, площади, габариты, расстояния, углы, диаметры
- **`inspect.interference`**: `bodies?, budget_s?, exclude_pairs?` → пересечения тел
- **`inspect.clearance`**: `bodies?, against?, min_volume?, clearance?, nearest?, skip_within?, tolerance?`
- **`inspect.center_of_mass`**: `bodies?`
- **`inspect.continuity`**: `body?, edges?, samples?` (проверка G0..G4 швов)
- **`inspect.minimum_radius`**: `curves? | edges? | faces?`
- **`inspect.compare`**: `a, b: body_names, tolerance?`
- **`inspect.parameter_sweep`** / **`inspect.parameter_variants`** (тест устойчивости параметрики без изменения модели)
- **`document.inspect`**: `measure?, sketch_counts?, timeline?, bodies?`
- **`document.units`**: `units: mm|cm|m|in|ft`
- **`document.revision`**
- **`select.set`** / **`select.clear`** / **`selection.get`** / **`selection.delete`** / **`browser.visibility`** (`visible: bool`, `items? | joints? | features? | folder? | paths?`, `isolate?`)
- **`material.assign`**: `bodies: [names], material: name`
- **`material.create`** / **`material.edit`** / **`material.list`** / **`material.inspect`** / **`material.delete`**
- **`edit.undo`** / **`edit.redo`** / **`edit.checkpoint`** / **`edit.restore_checkpoint`**
- **`file.new`** / **`doc.open`** / **`file.insert_step`** / **`file.insert_mesh`** / **`file.save`** / **`file.save_as`** *(только `.json`, НЕ `.sc`/`.solidcraft`)*
- **`file.export`**: `path`, `format?: stl|stla|obj|step|glb|urdf|json`, `bodies?`, `quality?: standard|fine|finest`, `objects?: body|component`, `lay_on_print_faces?: bool` (+ `file.export_step`, `file.export_stl`, `file.export_obj`, `file.export_urdf`, `file.save_mesh`, `sketch.export_dxf`). **НЕ использовать ZIP-форматы `3mf`, `3mf-tagged`, `file.export_3mf`, `.sc`, `.solidcraft`.**
