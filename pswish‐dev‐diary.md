* Week 1: Team prototype work, week1. We worked on transcribing the provided code then proceeded to refactor and trace down errors. Team leveraged current Rust knowledge to continue improving. Teammate G continued on their own after class

* Week 2: Team prototype 11, team worked on implementing latest code changes from prototype 0, 111 was basically empty. Began factoring the win condition. 

* Week 4: Worked on trying to refactor the avenue and street function in the rust address problem. 
I ended the day with chasing a theory:
```
use rand::Rng;

pub mod city_drawer;

#[derive(Debug)]
pub struct Avenue {
    pub x: usize,
}

#[derive(Debug)]
pub struct Street {
    pub y: usize,
}

#[derive(Debug)]
pub enum Road {
    Avenue(Avenue),
    Street(Street),
}

use crate::city_drawer::{city_drawer, AddressAvenue, AddressStreet, HEIGHT, WIDTH};

fn gen_random_roads(bound: usize) -> Vec<Road> {
    let mut rng = rand::thread_rng();
    let mut n_s_avenues = Vec::new();
    let mut e_w_streets = Vec::new();
    // let mut roads = Vec::new();

    let mut pos = 0;
    while pos < bound {
        let next_pos_avenue = rng.gen_range(1..10);
        let next_pos_street = rng.gen_range(0..10);

        pos += next_pos_avenue;
        if pos < bound {
            roads.push(Road::Avenue(Avenue { x: pos }));
        }
        pos += next_pos_street;
        if pos < bound {
            roads.push(Road::Street(Street { y: pos }));
        }
    }
    // n_s_avenues.sort.by(|a, b| a.x.cmp(&b.x));
    // e_w_streets.sort.by(|a, b| a.y.cmp(&b.y));

    city_drawer(&mut n_s_avenues, &mut e_w_streets);

    let mut roads = Vec::new();
    for avenue in n_s_avenues {
        roads.push(Road::Avenue(avenue));
    }
    for street in e_w_streets {
        roads.push(Road::Street(street));
    }

    for _ in 0..rng.gen_range(1..bound) {}
    roads
}

fn main() {
    println!("Hello, city!");
    // let (mut n_s_avenues, mut e_w_streets) = gen_random_streets(WIDTH, HEIGHT);
    let bound = 100;
    let roads = gen_random_roads(bound);
    println!("Generated roads: {:?}", roads);
}
```
 