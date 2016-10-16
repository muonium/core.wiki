Muonium is an encrypted cloud, created against the GAYFAM, governments... and to protect users privacy.

# Ethical

Muonium was created to protect the users privacy on the Internet, especially for the cloud storage. We want to build a secure Internet. We think that the privacy is a fundamental right, a human is defined by its private life, its personality and mind, and some other things.

That's why we created Muonium, an encrypted cloud storage.

We wrote an ethical text (http://muonium.github.io), to walk on the right path.

# Technical overview

We use SJCL, which is developed by some scientists of the Stanford University, it's an AES implementation in JavaScript.

We will hash with SHA-384 the password and the passphrase at the client-side (your side), and hash a second time with bCrypt in PHP at the server-side (our side) and finally encrypt at the front-end (client-side) the files with AES-256.

That mean only the user (you) will be able to access his files. Even the Muonium team won't be able to see what's going on your space. Oh, yes, we will be able to see the title of the file and the size. The content of the files will be something like that : “grdjbidbjdo”.

About the storage system, we will use GlusterFS, to store a massive data quantity (some petabytes).

Muonium is fully opensource : http://github.com/muonium

Check our website if you want : http://muonium.ch

We're looking for contributors, because we want to create a community around our project (we haven't any community yet). This opensource community will be able to help us to grow up correctly, with many different points of view. Currently, we're only three, whose one of us is the only developer of the core team (Dylan Clement on http://github.com/hitoshi54). So we have only three points of view which means that we are limited in some case.

# Journey

We will launch a private beta around December, to show our work to some persons who are interested in our project. If we consider that enough persons are interested about Muonium, we will launch a kickstarter crowdfunding in February. The private beta will be very ugly, due to our focus on the features.

The money will allow us to create the company, to buy and install servers and allows us to dedicate our whole time on it. At the same time than the company creation, we will start the enterprise support, of course, the project will provide paid plans, but to allow us to deliver more storage space for the users, we have to make money, and to live thanks to this project. We will also have to make money, to do this we do not want to make users pay for their privacy.
So the best way is to contact an incubator and to create an enterprise support, we'll use the both solutions.

Currently, and until we create the company, we can not hash the passphrases (Due to the French laws, we do not want to go in jail). That's why we will wait to be able to create the company to hash all the passphrases.

# About us

We are French high school students, and French degree students, who are passionate about Science and computing. We are not security experts.That's why we want to create an opensource community around Muonium to solve this problem (yea the current code is certainly full of security issues so it's a problem). We aren't alone, we are helped by some people who gives us advices.

# Why are there paid plan but no obligation for users to pay?

Firstly server housing cost a lot of money. Without forgetting that energy isn't free. And we must feed ourselves to survive because we will dedicate our whole time on Muonium.
#Storage 

We cannot (for the moment) make an unlimited space storage. It's not possible for now, but we are thinking about a concept to clear the limits of storage space. Yes, we will make an alternative that will be decentralized.

All of this text isn't something to become famous or to get money, we want to build a secure Internet, in which, nobody can take the privacy of the other, in which, people have to possibility to know what code is behind the application. Internet have to be more secure, it was not created to rape people privacy, it was created to communicate and not to make money thanks to our private life. But to make an Internet like we dream, we have to act that is why we're building Muonium, and we want to see many alternatives for Muonium, like there are many alternatives for Dropbox (for example). The goal isn't to say  “encrypted data”, the goal is to say “look at the code before using it”. Because everyone can create an application telling “encrypted files”, but less can really do this. It requires time and passion.


# Run
We cannot deploy Muonium in France, due to the French cryptography laws.
We will perhaps deploy Muonium in Estonia, Lithuania, or Germany. Switzerland disappointed us because the voted a law about inquiry.
If you are able to help us about the cryptography laws (whatever the State), you can help us to make our choice.

#What next ?

If we get enough popularity, we'll make conferences, make petitions, we will act with several non-governmental organization to make a better world.
We'll also launch some other projects (only if we recruit developers) to protect online privacy.

# Thanks to

- **Romain Claveau** (http://github.com/Ne0blast) : to start Muonium with us and to contribute to the project with your advices.
- **Quentin Thomas** : for the base code
- **Arnaud Defay** : for a part of the design
- **Teachers of the higher technician diploma** : for their time and advices
- **Olivier** : For a part of the Spanish translation corrections
- **Andy Yen** (http://protonmail.com/about) : for his time and advices

**Andy Yen gives just to us some advices, he's not a part of the core team.**

[facebook](https://facebook.com/muoniumcloud/)
[twitter](https://twitter.com/muoniumcloud/)