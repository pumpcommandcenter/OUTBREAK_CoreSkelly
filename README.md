# OUTBREAK_CoreSkelly
Core skeleton for outbreak.
Player system
✔ Enemy system
✔ AI state machine
✔ Wave director
✔ Spawn scaling system
✔ ECS architecture
[package]
name = "outbreak"
version = "0.1.0"
edition = "2021"

[dependencies]
bevy = "0.14"
rand = "0.8"
serde = { version = "1.0", features = ["derive"] }

use bevy::prelude::*;

mod player;
mod enemy;
mod wave;
mod ai;

use player::*;
use enemy::*;
use wave::*;

fn main() {
    App::new()
        .add_plugins(DefaultPlugins.set(WindowPlugin {
            primary_window: Some(Window {
                title: "OUTBREAK".into(),
                ..default()
            }),
            ..default()
        }))
        .add_systems(Startup, setup)
        .add_systems(Update, (
            player_movement_system,
            enemy_ai_system,
            wave_system,
        ))
        .run();
}

fn setup(mut commands: Commands) {
    commands.spawn(Camera3dBundle::default());

    commands.spawn((
        Player,
        Health { current: 100.0 },
    ));
}

use bevy::prelude::*;

#[derive(Component)]
pub struct Player;

#[derive(Component)]
pub struct Health {
    pub current: f32,
}

#[derive(Component)]
pub struct Stamina {
    pub value: f32,
}

#[derive(Component)]
pub struct Inventory {
    pub ammo: u32,
}

use bevy::prelude::*;

#[derive(Component)]
pub struct Enemy;

#[derive(Component)]
pub struct EnemyType {
    pub kind: EnemyKind,
}

#[derive(Clone, Copy)]
pub enum EnemyKind {
    Walker,
    Runner,
    Screamer,
    Crusher,
}

#[derive(Component)]
pub struct Health {
    pub current: f32,
}

#[derive(Component)]
pub struct Target {
    pub entity: Option<Entity>,
}

#[derive(Component)]
pub struct Position(pub Vec3);

#[derive(Component)]
pub struct Velocity(pub Vec3);

#[derive(Component)]
pub struct Damage(pub f32);

#[derive(Component)]
pub struct AttackCooldown(pub f32);

#[derive(Clone, Copy, Debug, PartialEq)]
pub enum AIState {
    Idle,
    Roam,
    Chase,
    Attack,
    Search,
    Enrage,
    Dead,
}

use bevy::prelude::*;

#[derive(Component)]
pub struct AI {
    pub state: AIState,
    pub detection_range: f32,
    pub attack_range: f32,
}

use bevy::prelude::*;
use crate::enemy::*;

pub fn enemy_ai_system(
    mut enemies: Query<(&mut AI, &mut Transform, &Enemy)>,
    player: Query<&Transform, With<Player>>,
) {
    let player_pos = if let Ok(p) = player.get_single() {
        p.translation
    } else {
        return;
    };

    for (mut ai, mut transform, _enemy) in enemies.iter_mut() {
        let distance = transform.translation.distance(player_pos);

        match ai.state {
            AIState::Idle => {
                if distance < ai.detection_range {
                    ai.state = AIState::Chase;
                }
            }

            AIState::Chase => {
                let dir = (player_pos - transform.translation).normalize();
                transform.translation += dir * 0.05;

                if distance < ai.attack_range {
                    ai.state = AIState::Attack;
                }
            }

            AIState::Attack => {
                // placeholder attack logic
                if distance > ai.attack_range {
                    ai.state = AIState::Chase;
                }
            }

            AIState::Dead => {}
            _ => {}
        }
    }
}

use bevy::prelude::*;

#[derive(Resource)]
pub struct WaveState {
    pub wave: u32,
    pub timer: f32,
    pub enemies_alive: u32,
}

pub fn setup(mut commands: Commands) {
    commands.insert_resource(WaveState {
        wave: 1,
        timer: 0.0,
        enemies_alive: 0,
    });
}

use bevy::prelude::*;
use rand::Rng;

use crate::enemy::*;

pub fn wave_system(
    mut commands: Commands,
    time: Res<Time>,
    mut wave_state: ResMut<WaveState>,
) {
    wave_state.timer += time.delta_seconds();

    // spawn every 10 seconds for testing
    if wave_state.timer > 10.0 {
        wave_state.timer = 0.0;
        wave_state.wave += 1;

        spawn_wave(&mut commands, wave_state.wave);
    }
}

fn spawn_wave(commands: &mut Commands, wave: u32) {
    let mut rng = rand::thread_rng();

    let base_count = 5 + wave * 2;

    for _ in 0..base_count {
        let enemy_type = if wave < 3 {
            EnemyKind::Walker
        } else if wave < 6 {
            if rng.gen_bool(0.5) {
                EnemyKind::Runner
            } else {
                EnemyKind::Walker
            }
        } else {
            let roll = rng.gen_range(0..3);
            match roll {
                0 => EnemyKind::Walker,
                1 => EnemyKind::Runner,
                _ => EnemyKind::Screamer,
            }
        };

        commands.spawn((
            Enemy,
            EnemyType { kind: enemy_type },
            AI {
                state: AIState::Chase,
                detection_range: 20.0,
                attack_range: 2.0,
            },
            Transform::default(),
        ));
    }
}
use bevy::prelude::*;
use bevy::math::Vec3;

pub fn weapon_fire_system(
    camera_q: Query<&Transform, With<Player>>,
    mut commands: Commands,
    mouse: Res<Input<MouseButton>>,
) {
    if !mouse.just_pressed(MouseButton::Left) {
        return;
    }

    let cam = camera_q.single();

    let origin = cam.translation;
    let direction = cam.forward();

    // simple raycast direction
    let ray = Ray3d::new(origin, direction);

    commands.spawn(ShotEvent { ray });
}

pub struct ShotEvent {
    pub ray: Ray3d,
}

pub fn hit_detection_system(
    mut enemies: Query<(Entity, &Transform, &mut Health), With<Enemy>>,
    shots: Query<&ShotEvent>,
) {
    for shot in shots.iter() {
        for (entity, transform, mut health) in enemies.iter_mut() {
            let dist = transform.translation.distance(shot.ray.origin);

            if dist < 2.0 {
                health.current -= 25.0;
            }
        }
    }
}

#[derive(Component)]
pub struct Recoil {
    pub kickback: f32,
    pub recovery: f32,
}

pub fn recoil_system(
    mut query: Query<(&mut Transform, &mut Recoil)>,
    time: Res<Time>,
) {
    for (mut transform, mut recoil) in query.iter_mut() {
        transform.rotation *= Quat::from_rotation_x(-recoil.kickback * time.delta_seconds());
        recoil.kickback *= recoil.recovery;
    }
}

#[derive(Component)]
pub struct Ammo {
    pub current: u32,
    pub max: u32,
}

pub fn reload_system(
    keyboard: Res<Input<KeyCode>>,
    mut query: Query<&mut Ammo>,
) {
    if keyboard.just_pressed(KeyCode::R) {
        for mut ammo in query.iter_mut() {
            ammo.current = ammo.max;
        }
    }
}

#[derive(Clone, Copy, PartialEq)]
pub enum AIState {
    Idle,
    Patrol,
    Chase,
    Attack,
    Search,
    Enrage,
}

pub fn swarm_system(
    mut enemies: Query<&mut Transform, With<Enemy>>,
) {
    let mut center = Vec3::ZERO;
    let count = enemies.iter().len() as f32;

    for t in enemies.iter() {
        center += t.translation;
    }

    center /= count.max(1.0);

    for mut t in enemies.iter_mut() {
        let dir = (center - t.translation).normalize();
        t.translation += dir * 0.02;
    }
}

pub fn a_star_pathfind(start: Vec2, goal: Vec2) -> Vec<Vec2> {
    let mut path = vec![];

    let mut current = start;

    while current.distance(goal) > 1.0 {
        current += (goal - current).normalize();
        path.push(current);
    }

    path
}

pub fn scream_event_system(
    mut enemies: Query<&Transform, With<Enemy>>,
) {
    for enemy in enemies.iter() {
        if rand::random::<f32>() < 0.001 {
            for other in enemies.iter() {
                let dist = enemy.translation.distance(other.translation);

                if dist < 30.0 {
                    // alert nearby enemies
                }
            }
        }
    }
}

#[derive(Component)]
pub struct FogZone {
    pub density: f32,
}

#[derive(Component)]
pub struct Sanity {
    pub value: f32,
}

pub fn sanity_system(
    mut query: Query<&mut Sanity>,
    time: Res<Time>,
) {
    for mut sanity in query.iter_mut() {
        sanity.value -= 0.5 * time.delta_seconds();

        if sanity.value < 30.0 {
            // hallucinations trigger
        }
    }
}

pub fn hallucination_system(
    sanity: Query<&Sanity>,
) {
    for s in sanity.iter() {
        if s.value < 20.0 {
            // spawn fake enemies / distort camera
        }
    }
}

🧠 Server Authority Model
Server controls:
enemy spawning
damage calculation
wave system
Clients control:
input
camera
prediction
pub struct NetworkedEntity {
    pub id: u64,
    pub position: Vec3,
    pub velocity: Vec3,
}
pub fn replication_system() {
    // server sends state snapshots
    // clients interpolate positions
}
pub struct WaveDirector {
    pub wave: u32,
    pub intensity: f32,
}
pub fn wave_scaling(director: &mut WaveDirector) {
    director.intensity = (director.wave as f32) * 1.2;
}
[package]
name = "outbreak"
version = "0.2.0"
edition = "2021"

[dependencies]
bevy = "0.14"
rand = "0.8"
serde = { version = "1.0", features = ["derive"] }

use bevy::prelude::*;

mod core;
mod player;
mod combat;
mod enemy;
mod wave;
mod ai;

use core::*;
use player::*;
use combat::*;
use enemy::*;
use wave::*;

fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_plugins(CorePlugin)
        .add_plugins(PlayerPlugin)
        .add_plugins(CombatPlugin)
        .add_plugins(EnemyPlugin)
        .add_plugins(WavePlugin)
        .run();
}

use bevy::prelude::*;

pub struct CorePlugin;

impl Plugin for CorePlugin {
    fn build(&self, app: &mut App) {
        app.insert_resource(GameState::default())
           .add_systems(Startup, setup_world);
    }
}

#[derive(Resource)]
pub struct GameState {
    pub wave: u32,
}

impl Default for GameState {
    fn default() -> Self {
        Self { wave: 1 }
    }
}

fn setup_world(mut commands: Commands) {
    commands.spawn(Camera3dBundle::default());
}

use bevy::prelude::*;

pub struct PlayerPlugin;

impl Plugin for PlayerPlugin {
    fn build(&self, app: &mut App) {
        app.add_systems(Startup, spawn_player)
           .add_systems(Update, player_movement);
    }
}

#[derive(Component)]
pub struct Player;

#[derive(Component)]
pub struct Speed(pub f32);

fn spawn_player(mut commands: Commands) {
    commands.spawn((
        Player,
        Speed(5.0),
        Transform::from_xyz(0.0, 1.0, 0.0),
        GlobalTransform::default(),
    ));
}

fn player_movement(
    keyboard: Res<Input<KeyCode>>,
    mut query: Query<(&mut Transform, &Speed), With<Player>>,
    time: Res<Time>,
) {
    for (mut transform, speed) in query.iter_mut() {
        let mut direction = Vec3::ZERO;

        if keyboard.pressed(KeyCode::W) { direction.z -= 1.0; }
        if keyboard.pressed(KeyCode::S) { direction.z += 1.0; }
        if keyboard.pressed(KeyCode::A) { direction.x -= 1.0; }
        if keyboard.pressed(KeyCode::D) { direction.x += 1.0; }

        transform.translation += direction.normalize_or_zero() * speed.0 * time.delta_seconds();
    }
}

use bevy::prelude::*;

pub struct CombatPlugin;

impl Plugin for CombatPlugin {
    fn build(&self, app: &mut App) {
        app.add_systems(Update, weapon_fire_system);
    }
}

#[derive(Component)]
pub struct Health {
    pub value: f32,
}

use bevy::prelude::*;

pub fn weapon_fire_system(
    mouse: Res<Input<MouseButton>>,
    camera_q: Query<&Transform, With<Camera>>,
    mut enemies: Query<(&Transform, &mut Health)>,
) {
    if !mouse.just_pressed(MouseButton::Left) {
        return;
    }

    let camera = camera_q.single();
    let origin = camera.translation;
    let forward = camera.forward();

    let ray_dir = forward.normalize();

    for (transform, mut health) in enemies.iter_mut() {
        let to_enemy = transform.translation - origin;
        let distance = to_enemy.length();

        let angle = ray_dir.dot(to_enemy.normalize());

        // simple cone hit detection
        if distance < 50.0 && angle > 0.98 {
            health.value -= 25.0;
        }
    }
}

use bevy::prelude::*;

pub struct EnemyPlugin;

impl Plugin for EnemyPlugin {
    fn build(&self, app: &mut App) {
        app.add_systems(Startup, spawn_test_enemies)
           .add_systems(Update, enemy_life_system);
    }
}

#[derive(Component)]
pub struct Enemy;

#[derive(Component)]
pub struct Health {
    pub value: f32,
}

use bevy::prelude::*;
use rand::Rng;

pub fn spawn_test_enemies(mut commands: Commands) {
    let mut rng = rand::thread_rng();

    for _ in 0..10 {
        commands.spawn((
            Enemy,
            Health { value: 100.0 },
            Transform::from_xyz(
                rng.gen_range(-10.0..10.0),
                0.0,
                rng.gen_range(-10.0..10.0),
            ),
        ));
    }
}

use bevy::prelude::*;

pub fn enemy_life_system(
    mut commands: Commands,
    query: Query<(Entity, &Health), With<Enemy>>,
) {
    for (entity, health) in query.iter() {
        if health.value <= 0.0 {
            commands.entity(entity).despawn();
        }
    }
}

use bevy::prelude::*;

pub struct WavePlugin;

impl Plugin for WavePlugin {
    fn build(&self, app: &mut App) {
        app.insert_resource(WaveTimer::default())
           .add_systems(Update, wave_system);
    }
}

#[derive(Resource)]
pub struct WaveTimer {
    pub timer: f32,
}

impl Default for WaveTimer {
    fn default() -> Self {
        Self { timer: 0.0 }
    }
}

use bevy::prelude::*;
use rand::Rng;

pub fn wave_system(
    time: Res<Time>,
    mut timer: ResMut<WaveTimer>,
    mut commands: Commands,
) {
    timer.timer += time.delta_seconds();

    if timer.timer > 10.0 {
        timer.timer = 0.0;

        spawn_wave(&mut commands);
    }
}

fn spawn_wave(commands: &mut Commands) {
    let mut rng = rand::thread_rng();
    let count = rng.gen_range(5..15);

    for _ in 0..count {
        commands.spawn((
            Enemy,
            Health { value: 50.0 },
            Transform::from_xyz(
                rng.gen_range(-15.0..15.0),
                0.0,
                rng.gen_range(-15.0..15.0),
            ),
        ));
    }
}
use bevy::prelude::*;

#[derive(Component)]
pub struct PlayerCamera;

#[derive(Component)]
pub struct Look {
    pub sensitivity: f32,
    pub yaw: f32,
    pub pitch: f32,
}

use bevy::prelude::*;

pub fn mouse_look_system(
    mut motion: EventReader<MouseMotion>,
    mut query: Query<(&mut Transform, &mut Look), With<PlayerCamera>>,
) {
    let mut delta = Vec2::ZERO;

    for event in motion.read() {
        delta += event.delta;
    }

    for (mut transform, mut look) in query.iter_mut() {
        look.yaw -= delta.x * look.sensitivity * 0.001;
        look.pitch -= delta.y * look.sensitivity * 0.001;

        look.pitch = look.pitch.clamp(-1.5, 1.5);

        transform.rotation = Quat::from_axis_angle(Vec3::Y, look.yaw)
            * Quat::from_axis_angle(Vec3::X, look.pitch);
    }
}

#[derive(Component)]
pub struct Weapon {
    pub ammo: u32,
    pub mag_size: u32,
    pub recoil: f32,
    pub spread: f32,
    pub fire_rate: f32,
    pub cooldown: f32,
}

use bevy::prelude::*;
use rand::Rng;

pub fn weapon_fire_system(
    mouse: Res<Input<MouseButton>>,
    time: Res<Time>,
    mut weapons: Query<(&mut Weapon, &Transform, &GlobalTransform)>,
    mut enemies: Query<(&Transform, &mut Health)>,
) {
    let mut rng = rand::thread_rng();

    for (mut weapon, transform, global) in weapons.iter_mut() {
        weapon.cooldown -= time.delta_seconds();

        if mouse.pressed(MouseButton::Left) && weapon.cooldown <= 0.0 && weapon.ammo > 0 {
            weapon.cooldown = weapon.fire_rate;
            weapon.ammo -= 1;

            let origin = global.translation();
            let forward = transform.forward();

            let spread = weapon.spread;

            let dir = Vec3::new(
                forward.x + rng.gen_range(-spread..spread),
                forward.y + rng.gen_range(-spread..spread),
                forward.z + rng.gen_range(-spread..spread),
            );

            for (enemy_transform, mut health) in enemies.iter_mut() {
                let to_enemy = enemy_transform.translation - origin;

                let distance = to_enemy.length();
                let angle = dir.normalize().dot(to_enemy.normalize());

                if distance < 60.0 && angle > 0.97 {
                    health.value -= 35.0;
                }
            }
        }
    }
}

use bevy::prelude::*;

pub fn reload_system(
    keyboard: Res<Input<KeyCode>>,
    mut weapons: Query<&mut Weapon>,
) {
    if keyboard.just_pressed(KeyCode::R) {
        for mut weapon in weapons.iter_mut() {
            weapon.ammo = weapon.mag_size;
        }
    }
}

pub fn a_star(start: Vec2, goal: Vec2) -> Vec<Vec2> {
    let mut path = vec![];
    let mut current = start;

    while current.distance(goal) > 1.0 {
        let dir = (goal - current).normalize();
        current += dir * 0.5;
        path.push(current);
    }

    path
}

#[derive(Clone, Copy, PartialEq)]
pub enum AIState {
    Idle,
    Patrol,
    Chase,
    Attack,
    Flank,
}

use bevy::prelude::*;

pub fn enemy_ai_system(
    mut enemies: Query<(&mut Transform, &mut AIState), With<Enemy>>,
    player: Query<&Transform, With<Player>>,
) {
    let player_pos = player.single().translation;

    for (mut transform, mut state) in enemies.iter_mut() {
        let distance = transform.translation.distance(player_pos);

        match *state {
            AIState::Idle => {
                if distance < 25.0 {
                    *state = AIState::Chase;
                }
            }

            AIState::Chase => {
                let dir = (player_pos - transform.translation).normalize();
                transform.translation += dir * 0.08;

                if distance < 6.0 {
                    *state = AIState::Attack;
                }

                if distance > 20.0 {
                    *state = AIState::Flank;
                }
            }

            AIState::Flank => {
                let offset = Vec3::new(3.0, 0.0, 3.0);
                let target = player_pos + offset;

                let dir = (target - transform.translation).normalize();
                transform.translation += dir * 0.06;

                if distance < 10.0 {
                    *state = AIState::Chase;
                }
            }

            AIState::Attack => {
                if distance > 6.0 {
                    *state = AIState::Chase;
                }
            }

            _ => {}
        }
    }
}

pub fn swarm_system(
    mut enemies: Query<&mut Transform, With<Enemy>>,
) {
    let mut center = Vec3::ZERO;
    let count = enemies.iter().len() as f32;

    for t in enemies.iter() {
        center += t.translation;
    }

    center /= count.max(1.0);

    for mut t in enemies.iter_mut() {
        let dir = (center - t.translation).normalize();
        t.translation += dir * 0.02;
    }
}

use bevy::prelude::*;

#[derive(Component)]
pub struct Fog {
    pub density: f32,
}

#[derive(Component)]
pub struct Sanity {
    pub value: f32,
}

pub fn sanity_system(
    time: Res<Time>,
    mut query: Query<&mut Sanity>,
) {
    for mut sanity in query.iter_mut() {
        sanity.value -= 2.0 * time.delta_seconds();
        sanity.value = sanity.value.max(0.0);

        if sanity.value < 40.0 {
            // trigger audio distortion / camera shake
        }
    }
}

pub fn hallucination_system(
    sanity: Query<&Sanity>,
) {
    for s in sanity.iter() {
        if s.value < 25.0 {
            // spawn fake enemy shadows
            // flicker lights
            // distort camera FOV slightly
        }
    }
}
