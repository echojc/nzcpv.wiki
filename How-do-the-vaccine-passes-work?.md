With the vaccine passes coming into widespread use soon, it's good to have a general understanding of how they work, and more importantly _why_ we can use and trust them to indicate the vaccination status of an individual.

This is especially important for business owners, event organisers, and so on, who need to scan and validate passes in order to meet the requirements for operating under the traffic light system.

### Other resources
* [General information about the passes](https://covid19.govt.nz/covid-19-vaccines/covid-19-vaccination-certificates/my-vaccine-pass/) (covid19.govt.nz)
* [Technical specification published by the Ministry of Health](https://nzcp.covid19.health.nz/) (nzcp.covid19.health.nz)
* [Official NZ Pass Verifier app](https://health.govt.nz/node/15219) (health.govt.nz)
* [My implementation written in Go](https://github.com/echojc/nzcpv) (github.com/echojc)
* [Javascript implementation by the team from vaxx.nz](https://github.com/vaxxnz/nzcp-js) (github.com/vaxxnz)

# What's a QR code?

Think of a QR code as a 2D barcode. A typical product barcode is one-dimensional and probably encodes some kind of identification number. On the other hand, a QR code typically contains arbitrary data encoded into a two-dimensional grid. Because of this, QR codes can generally contain more information than a barcode and this means they are a convenient way to pass data between devices - for example, a website link or contact information.

Physically, it works the same way as a barcode: the light and dark parts of the code form a particular pattern that a scanning device can convert into meaningful data - and this is how data from your pass gets communicated to the verifier app.

# What data does the vaccine pass contain?

In short, each pass contains the information printed on the pass, plus several more pieces of unprinted data:<sup>1</sup>

| Data           | Example                                         | Printed? |
| -------------- | ----------------------------------------------- | :------: |
| Given name     | `Jack`                                          | yes      |
| Family name    | `Sparrow`                                       | yes      |
| Date of birth  | `1960-04-16`                                    | yes      |
| Expiry date    | `2031-11-03`                                    | yes      |
| Issue date     | `2021-11-03`                                    | no       |
| Issuer         | `did:web:nzcp.covid19.health.nz`                | no       |
| Unique pass ID | `urn:uuid:60a4f54d-4e30-4332-be33-ad78b1eafa4b` | no       |
| Signature      | arbitrary data                                  | no       |

When your code is scanned, the scanning device parses all this data out of the QR code so that it can display it to the user. Note that although the expiry date is printed on the pass, the [official app](https://www.health.govt.nz/node/15219) chooses not to display it on the device's screen.

# How does verification work?

Verifying a pass is the most important feature of the system. Since the data on a pass is publicly accessible, how can we know that someone who has a pass really is vaccinated?

* Can you give your (valid) pass to someone else?
* Can you alter a pass (e.g. by changing the name on it)?
* Can you create fake passes?

The system wouldn't work if any of these things could be done. To prevent these things from happening, the data in the pass is _signed_.

Signing is a practice using cryptography to mathematically prove that certain pieces of data have not be tampered with. This is why each pass contains a _signature_: a pair of ~80-digit numbers<sup>2</sup> that can be used to mathematically determine whether the data in the pass has been changed.

Moreover, the maths ensures that only someone in possession of what is called the _private key_ is able to generate these signatures for a pass. From a practicality standpoint, it is impossible for anyone without this key to calculate a valid signature. The private key for the vaccine passes is (presumably) kept under lock-and-key at the Ministry of Health.

In practice, this means that **any vaccine pass that passes verification is guaranteed to be genuine**. Any attempt to change even one bit of information in a pass will mean that the pass can no longer validate.

# But what if I just give my pass to someone else?

Good question! [All this theoretical security means nothing](https://xkcd.com/538/) if there was no way to tie a pass to a person. 

Practically, the only way to ensure that the person presenting a pass is the same as the person identified by the pass is to through the use of a secondary photo ID. Anyone validating these passes needs to confirm two things:
* The pass itself is valid, _and_
* The bearer of a pass is indeed the person identified by the pass.

# So what does this mean for me?

* **Bring photo ID.** Since the only identification information on a pass is your name and date of birth, a driver's license or similar is needed to properly establish that a pass actually belongs to you.
* **Passes are secure.** Any pass that validates is guaranteed to be a genuine pass issued by the Ministry of Health. It is impossible from a practicality standpoint to create a fake pass.
  * Following from this, there is no black market for passes since they can't be faked or given to someone else (provided photo ID is used).
* **Personally identifiable information is unencrypted.** This makes sense from a technical perspective, but if you are concerned about privacy, make sure you either trust the person doing the scanning, or make sure they are using the official app which doesn't keep any records. Legislation is being drafted to limit what data may or may not be retained.<sup>3</sup>

***

###### Notes

<sup>1</sup> Passes also contain extra data to conform to certain standards. Under the hood, the pass is a [verifiable credential](https://www.w3.org/TR/vc-data-model/), formatted as a [COSE structure](https://datatracker.ietf.org/doc/html/rfc8152), which is then [base32 encoded](https://datatracker.ietf.org/doc/html/rfc4648#section-6).

<sup>2</sup> Passes are signed with ECDSA using P-256 and SHA-256; 256 bits approximates to roughly 80 digits in decimal.

<sup>3</sup> See [https://github.com/minhealthnz/nzcovidpass-spec#third-party-verifier-apps](https://github.com/minhealthnz/nzcovidpass-spec#third-party-verifier-apps).