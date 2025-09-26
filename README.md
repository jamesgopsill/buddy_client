# Buddy Client

This crate contains a http client for the Buddy Board Web API that exist for the Prusa 3D printers. The API features endpoints related to Octoprint and Prusa's own PrusaLink service. The functions calls feature `octo` and `v1` in their names for the two variants respectively.

The client provides both async and sync clients. The async client is on by default and the sync client can be activated using the `blocking` feature flag. The async feature can be removed by setting `default-features = false` in your `Config.toml`.


## Example

Please see the [`examples`](https://github.com/jamesgopsill/buddy_client) folder for more examples but the following gives the general gist.

```rust
use buddy_client::{PrusaClient, structs::V1JobState};

#[tokio::main]
async fn main() {
    let ip = "[PRINTER_IP_ADDRESS]"
    let key = "[PRINTER_API_KEY]";

    let client = PrusaClient::new_async(ip, key);

    let version = client.version().await.unwrap();
    println!("{:?}", version);
}
```

## Support

If you find this crate useful, please consider supporting by:

- Downloading and using the crate.
- Raising issues and improvements on the GitHub repo.
- Recommending the crate to others.
- ⭐ the crate on GitHub.
- Sponsoring the [maintainers](https://github.com/sponsors/jamesgopsill).

## References

- <https://github.com/prusa3d/Prusa-Firmware-Buddy/tree/master/lib/WUI/link_content>

## Rust and  Manufacturing

Here are some more examples of Rust being used in the Manufacturing sector.

- [Meatpack](https://github.com/jamesgopsill/meatpack) - A Rust implementation of a gcode encoding algorithm that can increase the data density by a factor of two.
- [BinaryGcode](https://github.com/jamesgopsill/binarygcode) - A Rust implementation of the binary gcode standard.
- [Embassy Buddy](https://github.com/jamesgopsill/embassy-buddy>) - A Board Support Crate for the embassy embedded runtime and Prusa Buddy Board.


## Acknowledgements

I would like to thank the support from the [UKRI Innovation Launchpad Network+ Researchers-in-Residence and Booster Award schemes](https://innovationlaunchpad.group.shef.ac.uk/).
