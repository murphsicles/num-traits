# Num-Traits — Generic Numeric Traits for Zeta

A Zeta port of the Rust `num-traits` crate. Provides numeric traits for generic mathematics.

## Features

- `Num` — base trait for numeric types
- `Zero` and `One` — additive/multiplicative identities
- `Float` — floating-point operations
- `FromPrimitive` and `ToPrimitive` — numeric conversions
- `Signed` and `Unsigned` — sign information
- `Bounded` — min/max values
- `PrimInt` — primitive integer operations
- Various checked/saturating/wrapping arithmetic traits

## Usage

```zeta
use @math/num_traits.{Num, Zero, One};

fn sum<T: Num>(a: T, b: T) -> T {
    return a + b;
}

assert_eq(sum(1, 2), 3);

fn generic_add<T: Zero + One>(x: T) -> T {
    return x + T.one();
}
```

## Release Notes

### v0.2.19 — Numeric Traits for Zeta

- Initial Zeta port of `num-traits` v0.2.19
- Core traits: `Num`, `Zero`, `One`, `Float`, `Signed`, `Unsigned`, `Bounded`
- Conversion traits: `FromPrimitive`, `ToPrimitive`, `NumCast`, `AsPrimitive`
- Integer traits: `PrimInt` with checked, saturating, and wrapping operations
- Float constants via `FloatConst` trait
- `Pow`, `Inv`, `MulAdd`, `Euclid` traits
- MIT License
